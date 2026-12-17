---
title: "Backend lõi"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 5.1. </b> "
---


**Luồng:** `POST /analyze` → API Gateway → Lambda → Comprehend → DynamoDB → CloudWatch Logs.

#### 1.1 DynamoDB: bảng `sentiment-results`

| Thuộc tính | Kiểu | Ghi chú |
|-----------|------|---------|
| `id` | String | **Partition key** |
| `product_id` | String | mã sản phẩm |
| `text` | String | nội dung review |
| `sentiment` | String | POSITIVE / NEGATIVE / NEUTRAL / MIXED |
| `scores` | Map | `positive`, `negative`, `neutral`, `mixed` |
| `source` | String | `realtime` (API) hoặc `batch` (CSV) |
| `created_at` | String | **ISO 8601 UTC**, ví dụ `2026-12-09T10:15:00Z` |
| `expires_at` | Number | epoch giây, dùng cho **TTL** |

Tạo bảng: DynamoDB → **Create table**, tên `sentiment-results`, partition key `id` (String), chế độ **On-demand**. Sau đó:

1. **Additional settings → Time to Live (TTL)** → bật, attribute `expires_at`.
2. **Indexes → Create global index** (2 GSI, **Projection = All**):

| Tên index | Partition key | Sort key | Mục đích |
|-----------|---------------|----------|----------|
| `product_id-created_at-index` | `product_id` (S) | `created_at` (S) | xem review theo sản phẩm |
| `sentiment-created_at-index` | `sentiment` (S) | `created_at` (S) | lấy nhanh review tiêu cực, thống kê |

> [!IMPORTANT]
> `created_at` phải là **chuỗi ISO 8601** ở mọi nơi ghi dữ liệu (Lambda `analyze` và Lambda `batch`). GSI cố định kiểu khóa, ghi số vào khóa kiểu String sẽ báo `ValidationException`. GSI **không sửa được projection**, nếu chọn sai phải tạo lại.

![Tạo bảng DynamoDB](/images/5-Workshop/step1/s1-01.png)

#### 1.2 IAM role cho Lambda

IAM → Roles → Create role → AWS service → Lambda, tên `sentiment-analyze-role`:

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

`Resource: "*"` cho Comprehend là hợp lý vì action này không hỗ trợ giới hạn theo resource.

![IAM role](/images/5-Workshop/step1/s1-02.png)

#### 1.3 Lambda `sentiment-analyze-fn`

Lambda → Create function: tên `sentiment-analyze-fn`, Python 3.12, **arm64**, role `sentiment-analyze-role`. Timeout 10 giây, Memory 256 MB. Biến môi trường: `TABLE_NAME=sentiment-results`, `ALLOWED_ORIGIN=*` (đổi ở [Bước 5](../5.5-frontend/)).

Mã tham khảo (`lambda_function.py`):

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
    """CloudWatch Embedded Metric Format (xem Bước 6)."""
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
                            "sentiment": item["sentiment"], "latency_ms": latency}))  # không log nội dung review
    emit_metrics(ReviewsAnalyzed=1, NegativeReviews=int(item["sentiment"] == "NEGATIVE"),
                 AnalyzeLatency=latency)
    return resp(200, {"id": item["id"], "product_id": product_id, "sentiment": item["sentiment"],
                      "scores": {k: float(v) for k, v in item["scores"].items()}})
```

> Mã lỗi 400 cho dữ liệu sai, 500 chỉ cho lỗi hệ thống. Log là JSON có cấu trúc để lọc bằng CloudWatch Logs Insights.

![Tạo Lambda](/images/5-Workshop/step1/s1-03.png)

**Test trong Lambda:** tạo test event:

```json
{ "body": "{\"product_id\":\"P001\",\"text\":\"I love this product\"}" }
```

Kết quả mong đợi: `statusCode 200`, `sentiment = POSITIVE`. Mở DynamoDB → **Explore table items** thấy item mới; mở CloudWatch Logs `/aws/lambda/sentiment-analyze-fn` thấy log JSON.

![Test trong Lambda](/images/5-Workshop/step1/s1-04.png)
![Kết quả trong DynamoDB](/images/5-Workshop/step1/s1-05.png)

#### 1.5 API Gateway

1. API Gateway → **Create API** → **REST API** → tên `sentiment-api`.
2. **Create resource** `/analyze` (bật CORS) → **Create method** `POST`, Lambda proxy integration → `sentiment-analyze-fn`.
3. **Deploy API** → stage `prod`.
4. **Stages → prod → Stage details → Throttling**: Rate **5**, Burst **10**.

Invoke URL có dạng `https://<API_ID>.execute-api.ap-southeast-1.amazonaws.com/prod`.

![Tạo REST API](/images/5-Workshop/step1/s1-06.png)

Kiểm tra bằng curl (chưa có authorizer):

```bash
curl -X POST "$URL/analyze" -H "Content-Type: application/json" \
  -d '{"product_id":"P001","text":"I love this product"}'
```

![Gọi API thành công](/images/5-Workshop/step1/s1-07.png)

#### Kết quả cần có

- [x] Bảng có TTL và 2 GSI (projection All).
- [x] `POST /analyze` trả `sentiment` + `scores`, dữ liệu xuất hiện trong DynamoDB, log JSON trong CloudWatch.
