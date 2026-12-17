---
title: "Core Backend"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 5.1. </b> "
---


**Flow:** `POST /analyze` → API Gateway → Lambda → Comprehend → DynamoDB → CloudWatch Logs.

#### 1.1 DynamoDB: `sentiment-results` Table

| Attribute | Type | Notes |
|-----------|------|-------|
| `id` | String | **Partition key** |
| `product_id` | String | product ID |
| `text` | String | review content |
| `sentiment` | String | POSITIVE / NEGATIVE / NEUTRAL / MIXED |
| `scores` | Map | `positive`, `negative`, `neutral`, `mixed` |
| `source` | String | `realtime` (API) or `batch` (CSV) |
| `created_at` | String | **ISO 8601 UTC**, e.g. `2026-12-09T10:15:00Z` |
| `expires_at` | Number | epoch seconds, used for **TTL** |

Create the table: DynamoDB → **Create table**, name `sentiment-results`, partition key `id` (String), **On-demand** capacity mode. Then:

1. **Additional settings → Time to Live (TTL)** → enable, attribute `expires_at`.
2. **Indexes → Create global index** (2 GSIs, **Projection = All**):

| Index name | Partition key | Sort key | Purpose |
|------------|---------------|----------|---------|
| `product_id-created_at-index` | `product_id` (S) | `created_at` (S) | view reviews by product |
| `sentiment-created_at-index` | `sentiment` (S) | `created_at` (S) | quickly fetch negative reviews, statistics |

> [!IMPORTANT]
> `created_at` must be an **ISO 8601 string** everywhere data is written (Lambda `analyze` and Lambda `batch`). GSI key types are fixed—writing a number into a String key raises `ValidationException`. A GSI's **projection cannot be edited**; if chosen incorrectly, it must be recreated.

![Create DynamoDB table](/images/5-Workshop/step1/s1-01.png)

#### 1.2 IAM Role for Lambda

IAM → Roles → Create role → AWS service → Lambda, name `sentiment-analyze-role`:

- Managed policy: `AWSLambdaBasicExecutionRole`.
- Inline policy `analyze-permissions`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "comprehend:DetectSentiment", "Resource": "*" },
    { "Effect": "Allow", "Action": "dynamodb:PutItem",
      "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/sentiment-results" }
  ]
}
```

`Resource: "*"` for Comprehend is appropriate because this action does not support resource-level restrictions.

![IAM role](/images/5-Workshop/step1/s1-02.png)

#### 1.3 Lambda `sentiment-analyze-fn`

Lambda → Create function: name `sentiment-analyze-fn`, Python 3.12, **arm64**, role `sentiment-analyze-role`. Timeout 10 seconds, Memory 256 MB. Environment variables: `TABLE_NAME=sentiment-results`, `ALLOWED_ORIGIN=*` (updated in [Step 5](../5.5-frontend/)).

Reference code (`lambda_function.py`):

```python
import json, os, time, uuid, logging
from datetime import datetime, timezone
from decimal import Decimal
import boto3

logger = logging.getLogger()
logger.setLevel(logging.INFO)
comprehend = boto3.client("comprehend")
table = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])
ORIGIN = os.environ.get("ALLOWED_ORIGIN", "*")
MAX_BYTES = 5000
TTL_SECONDS = 30 * 24 * 3600


def resp(status, body):
    return {"statusCode": status,
            "headers": {"Content-Type": "application/json",
                        "Access-Control-Allow-Origin": ORIGIN},
            "body": json.dumps(body)}


def emit_metrics(**m):
    """CloudWatch Embedded Metric Format (see Step 6)."""
    units = {"AnalyzeLatency": "Milliseconds"}
    print(json.dumps({
        "_aws": {"Timestamp": int(time.time() * 1000),
                 "CloudWatchMetrics": [{"Namespace": "SentimentApp", "Dimensions": [[]],
                                        "Metrics": [{"Name": k, "Unit": units.get(k, "Count")} for k in m]}]},
        **m}))


def lambda_handler(event, context):
    started = time.time()
    try:
        data = json.loads(event.get("body") or "{}")
    except json.JSONDecodeError:
        return resp(400, {"error": "Invalid JSON"})
    product_id = str(data.get("product_id") or "").strip()
    text = str(data.get("text") or "").strip()
    if not product_id:
        return resp(400, {"error": "product_id is required"})
    if not text:
        return resp(400, {"error": "text is required"})
    if len(text.encode("utf-8")) > MAX_BYTES:
        return resp(400, {"error": f"text exceeds {MAX_BYTES} bytes"})

    res = comprehend.detect_sentiment(Text=text, LanguageCode="en")
    now = int(time.time())
    item = {
        "id": str(uuid.uuid4()),
        "product_id": product_id,
        "text": text,
        "sentiment": res["Sentiment"],
        "scores": {k.lower(): Decimal(str(round(v, 4))) for k, v in res["SentimentScore"].items()},
        "source": "realtime",
        "created_at": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "expires_at": now + TTL_SECONDS,
    }
    table.put_item(Item=item)

    latency = int((time.time() - started) * 1000)
    logger.info(json.dumps({"event": "analyzed", "id": item["id"], "product_id": product_id,
                            "sentiment": item["sentiment"], "latency_ms": latency}))  # do not log review content
    emit_metrics(ReviewsAnalyzed=1, NegativeReviews=int(item["sentiment"] == "NEGATIVE"),
                 AnalyzeLatency=latency)
    return resp(200, {"id": item["id"], "product_id": product_id, "sentiment": item["sentiment"],
                      "scores": {k: float(v) for k, v in item["scores"].items()}})
```

> Status code 400 for invalid input, 500 only for system errors. Logs use structured JSON so they can be filtered with CloudWatch Logs Insights.

![Create Lambda](/images/5-Workshop/step1/s1-03.png)

**Test in Lambda:** create a test event:

```json
{ "body": "{\"product_id\":\"P001\",\"text\":\"I love this product\"}" }
```

Expected result: `statusCode 200`, `sentiment = POSITIVE`. Open DynamoDB → **Explore table items** to see the new item; open CloudWatch Logs `/aws/lambda/sentiment-analyze-fn` to see the JSON log.

![Test in Lambda](/images/5-Workshop/step1/s1-04.png)
![Result in DynamoDB](/images/5-Workshop/step1/s1-05.png)

#### 1.5 API Gateway

1. API Gateway → **Create API** → **REST API** → name `sentiment-api`.
2. **Create resource** `/analyze` (enable CORS) → **Create method** `POST`, Lambda proxy integration → `sentiment-analyze-fn`.
3. **Deploy API** → stage `prod`.
4. **Stages → prod → Stage details → Throttling**: Rate **5**, Burst **10**.

The Invoke URL has the form `https://<API_ID>.execute-api.ap-southeast-1.amazonaws.com/prod`.

![Create REST API](/images/5-Workshop/step1/s1-06.png)

Test with curl (no authorizer yet):

```bash
curl -X POST "$URL/analyze" -H "Content-Type: application/json" \
  -d '{"product_id":"P001","text":"I love this product"}'
```

![Successful API call](/images/5-Workshop/step1/s1-07.png)

#### Expected Outcomes

- [x] Table has TTL and 2 GSIs (projection All).
- [x] `POST /analyze` returns `sentiment` + `scores`, data appears in DynamoDB, and JSON logs appear in CloudWatch.
