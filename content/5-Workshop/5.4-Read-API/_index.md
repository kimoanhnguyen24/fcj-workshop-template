---
title: "Read API"
date: 2026-12-12
weight: 5
chapter: false
pre: " <b> 5.4. </b> "
---


| Endpoint | Query strategy |
|----------|----------------|
| `GET /reviews?sentiment=NEGATIVE&product_id=...` | If `product_id` is given: query product GSI (add a `sentiment` filter if provided). Only `sentiment` given: query sentiment GSI |
| `GET /stats/products` | Query sentiment GSI sequentially across all 4 values, aggregate by `product_id` |
| `GET /stats/trend?days=30` | Query sentiment GSI with `created_at >= now - days`, group by day |

There are only 4 sentiment values, so querying the GSI works without a `Scan`. At lab scale, Athena or QuickSight is unnecessary. At large scale, these 4 partitions would become hot partitions, in which case aggregated counters should be stored separately.

#### 4.0 Pre-coding checks

- `created_at` is a **UTC ISO 8601 string** (see Steps 1 and 3).
- The GSI `sentiment-created_at-index` must project `product_id` (**All**); if it is `KEYS_ONLY`, per-product statistics will miss `product_id`.
- The Lambda role needs `dynamodb:Query` on **both the table and `table/.../index/*`**. Missing `index/*` is the most common cause of `AccessDenied` errors.

#### 4.1 Create Lambda `sentiment-reader`

Python 3.12, **arm64**, timeout 15 seconds, 256 MB, handler `lambda_function.handler`. Environment variables: `TABLE_NAME=sentiment-results`, `IDX_PRODUCT=product_id-created_at-index`, `IDX_SENTIMENT=sentiment-created_at-index`, `ALLOWED_ORIGIN=*`.

Role `sentiment-reader-role`: `AWSLambdaBasicExecutionRole` + inline policy:

```json
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": ["dynamodb:Query"],
    "Resource": [
      "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/sentiment-results",
      "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/sentiment-results/index/*" ] }] }
```

![Create reader Lambda](/images/5-Workshop/step4/s4-01.png)
![Reader configuration](/images/5-Workshop/step4/s4-02.png)

#### 4.2 Code `lambda_function.py`

```python
import os, json, base64
from decimal import Decimal
from collections import defaultdict
from datetime import datetime, timedelta, timezone
import boto3
from boto3.dynamodb.conditions import Key, Attr

TABLE = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])
IDX_PRODUCT = os.environ.get("IDX_PRODUCT", "product_id-created_at-index")
IDX_SENTIMENT = os.environ.get("IDX_SENTIMENT", "sentiment-created_at-index")
ORIGIN = os.environ.get("ALLOWED_ORIGIN", "*")
SENTIMENTS = ["POSITIVE", "NEGATIVE", "NEUTRAL", "MIXED"]


def _default(o):
    if isinstance(o, Decimal):
        return float(o) if o % 1 else int(o)
    raise TypeError


def resp(status, body):
    return {"statusCode": status,
            "headers": {"Content-Type": "application/json", "Access-Control-Allow-Origin": ORIGIN},
            "body": json.dumps(body, default=_default, ensure_ascii=False)}


def log(**kw):
    print(json.dumps(kw, default=_default, ensure_ascii=False))


def query_all(**kwargs):
    items = []
    while True:
        r = TABLE.query(**kwargs)
        items.extend(r["Items"])
        if "LastEvaluatedKey" not in r:
            return items
        kwargs["ExclusiveStartKey"] = r["LastEvaluatedKey"]


# ---------- GET /reviews ----------
def list_reviews(qs):
    sentiment = (qs.get("sentiment") or "").upper() or None
    product_id = qs.get("product_id")
    if sentiment and sentiment not in SENTIMENTS:
        return resp(400, {"error": f"sentiment must be one of {SENTIMENTS}"})
    if not sentiment and not product_id:
        return resp(400, {"error": "sentiment or product_id is required"})
    try:
        limit = max(1, min(int(qs.get("limit", 20)), 100))
    except ValueError:
        return resp(400, {"error": "limit must be a number"})
    kwargs = {"ScanIndexForward": False}  # newest first
    if product_id:
        kwargs["IndexName"] = IDX_PRODUCT
        kwargs["KeyConditionExpression"] = Key("product_id").eq(product_id)
        if sentiment:
            kwargs["FilterExpression"] = Attr("sentiment").eq(sentiment)
    else:
        kwargs["IndexName"] = IDX_SENTIMENT
        kwargs["KeyConditionExpression"] = Key("sentiment").eq(sentiment)
    token = qs.get("next_token")
    if token:
        try:
            kwargs["ExclusiveStartKey"] = json.loads(base64.urlsafe_b64decode(token))
        except Exception:
            return resp(400, {"error": "invalid next_token"})
    # Filter is applied AFTER Limit, so a page may have fewer items -> loop until full
    items, last_key = [], kwargs.get("ExclusiveStartKey")
    while len(items) < limit:
        if last_key:
            kwargs["ExclusiveStartKey"] = last_key
        r = TABLE.query(Limit=limit - len(items), **kwargs)
        items.extend(r["Items"])
        last_key = r.get("LastEvaluatedKey")
        if not last_key:
            break
    out = {"items": items, "count": len(items)}
    if last_key:
        out["next_token"] = base64.urlsafe_b64encode(json.dumps(last_key).encode()).decode()
    return resp(200, out)


# ---------- GET /stats/products ----------
def stats_products(_qs):
    counts = defaultdict(lambda: dict.fromkeys(SENTIMENTS, 0))
    for s in SENTIMENTS:
        for it in query_all(IndexName=IDX_SENTIMENT, KeyConditionExpression=Key("sentiment").eq(s),
                            ProjectionExpression="product_id"):
            counts[it.get("product_id", "unknown")][s] += 1
    result = []
    for pid, c in counts.items():
        total = sum(c.values())
        result.append({"product_id": pid, "total": total, "counts": c,
                       "ratios": {k: round(v / total, 4) for k, v in c.items()}})
    result.sort(key=lambda x: x["total"], reverse=True)
    return resp(200, {"products": result})


# ---------- GET /stats/trend ----------
def stats_trend(qs):
    try:
        days = int(qs.get("days", 30))
    except ValueError:
        return resp(400, {"error": "days must be a number"})
    if not 1 <= days <= 90:
        return resp(400, {"error": "days must be between 1 and 90"})
    now = datetime.now(timezone.utc)
    start = (now - timedelta(days=days - 1)).replace(hour=0, minute=0, second=0, microsecond=0)
    start_iso = start.strftime("%Y-%m-%dT%H:%M:%SZ")
    daily = {(start + timedelta(days=i)).strftime("%Y-%m-%d"): dict.fromkeys(SENTIMENTS, 0)
             for i in range(days)}  # pre-fill empty days with 0
    for s in SENTIMENTS:
        for it in query_all(IndexName=IDX_SENTIMENT,
                            KeyConditionExpression=Key("sentiment").eq(s) & Key("created_at").gte(start_iso),
                            ProjectionExpression="created_at"):
            d = it["created_at"][:10]
            if d in daily:
                daily[d][s] += 1
    series = []
    for d, c in daily.items():
        total = sum(c.values())
        series.append({"date": d, "total": total, "counts": c,
                       "negative_ratio": round(c["NEGATIVE"] / total, 4) if total else 0})
    return resp(200, {"days": days, "series": series})


ROUTES = {"/reviews": list_reviews, "/stats/products": stats_products, "/stats/trend": stats_trend}


def handler(event, _ctx):
    path = event.get("resource") or event.get("path")
    fn = ROUTES.get(path)
    if not fn:
        return resp(404, {"error": "not found"})
    qs = event.get("queryStringParameters") or {}
    try:
        res = fn(qs)
        log(level="INFO", path=path, params=qs, status=res["statusCode"])
        return res
    except Exception as e:
        log(level="ERROR", path=path, params=qs, error=str(e))
        return resp(500, {"error": "internal error"})
```

> [!TIP]
> If using SAM, add `ReaderFunction` with `Policies: DynamoDBReadPolicy` (which already includes `index/*`) and 3 `Api` events (`/reviews`, `/stats/products`, `/stats/trend`, `Auth: Authorizer: CognitoAuthorizer`), then run `sam build && sam deploy`.

#### 4.3 Test in Lambda

Create test events: `product-p001` (`{"path":"/reviews","queryStringParameters":{"product_id":"P001"}}`), `negative-reviews` (`{"path":"/reviews","queryStringParameters":{"sentiment":"NEGATIVE"}}`), `empty` (`{"path":"/reviews","queryStringParameters":null}`, expect 400).

![Test product-p001](/images/5-Workshop/step4/s4-04.png)
![Result product-p001](/images/5-Workshop/step4/s4-05.png)
![Test negative-reviews](/images/5-Workshop/step4/s4-06.png)
![Result negative-reviews](/images/5-Workshop/step4/s4-07.png)
![Test empty](/images/5-Workshop/step4/s4-08.png)
![Result empty (400)](/images/5-Workshop/step4/s4-09.png)

#### 4.4 API Gateway

In `sentiment-api`, create the resources `/reviews`, `/stats/products`, `/stats/trend` (under parent resource `/stats`); on each resource create a **GET** method, Lambda proxy → `sentiment-reader`, Authorization = `cognito-authorizer`, enable CORS (do not attach authorizer to OPTIONS). Then **Deploy API** → `prod`.

![Grant DynamoDB permissions](/images/5-Workshop/step4/s4-03.png)
![Authorizer and Stage](/images/5-Workshop/step4/s4-10.png)
![API Resources tree](/images/5-Workshop/step4/s4-11.png)
![Integration request pointing to sentiment-reader](/images/5-Workshop/step4/s4-12.png)

#### 4.5 Test with curl

```bash
API=https://<API_ID>.execute-api.ap-southeast-1.amazonaws.com/prod
TOKEN=<id token from Cognito as in Step 2>

curl -i "$API/reviews?sentiment=NEGATIVE"                                  # 401
curl -s -H "Authorization: $TOKEN" "$API/reviews?sentiment=NEGATIVE&limit=5"
curl -s -H "Authorization: $TOKEN" "$API/reviews?product_id=P001&sentiment=NEGATIVE"
curl -s -H "Authorization: $TOKEN" "$API/stats/products"
curl -s -H "Authorization: $TOKEN" "$API/stats/trend?days=7"
# Error cases, must return 400
curl -s -H "Authorization: $TOKEN" "$API/reviews"
curl -s -H "Authorization: $TOKEN" "$API/reviews?sentiment=HAPPY"
curl -s -H "Authorization: $TOKEN" "$API/stats/trend?days=abc"
```

Verify: the sum of `total` in `/stats/products` equals the actual number of items in the table; `/stats/trend` has exactly `days` elements (empty days equal 0); JSON logs appear in CloudWatch.

![No token returns 401](/images/5-Workshop/step4/s4-13.png)
![Results of /reviews, /stats/products, /stats/trend](/images/5-Workshop/step4/s4-15.png)
![Error cases returning 400](/images/5-Workshop/step4/s4-16.png)

> [!WARNING]
> When taking screenshots of the token-retrieval command, **do not expose the password and IdToken** in the image. That screenshot has been excluded from the workshop; change the test user's password if it was accidentally exposed.

#### 4.6 Common errors (record in `docs/troubleshooting-log.md`)

| Symptom | Cause |
|---------|-------|
| 500, log `AccessDeniedException ... index/...` | Missing permission on `index/*` |
| `/stats/products` returns `unknown` or empty | GSI does not project `product_id`, or older items lack `product_id` |
| `/reviews` returns fewer items than `limit` while having `next_token` | Normal when a filter is applied; the code already loops to fill the page |
| `Decimal is not JSON serializable` | Missing `_default` function in `json.dumps` |
| Trend is shifted by a day | `created_at` is stored in local time instead of UTC |
