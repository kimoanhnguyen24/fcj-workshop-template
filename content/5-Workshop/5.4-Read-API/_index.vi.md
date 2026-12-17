---
title: "API đọc dữ liệu"
date: 2026-12-12
weight: 5
chapter: false
pre: " <b> 5.4. </b> "
---


| Endpoint | Cách truy vấn |
|----------|---------------|
| `GET /reviews?sentiment=NEGATIVE&product_id=...` | Có `product_id`: query GSI sản phẩm (filter thêm `sentiment` nếu có). Chỉ có `sentiment`: query GSI sentiment |
| `GET /stats/products` | Query GSI sentiment lần lượt 4 giá trị, gom nhóm theo `product_id` |
| `GET /stats/trend?days=30` | Query GSI sentiment với `created_at >= now - days`, gom theo ngày |

Sentiment chỉ có 4 giá trị nên query GSI được mà không cần `Scan`. Với quy mô lab thì không cần Athena hay QuickSight. Ở quy mô lớn 4 partition này sẽ thành hot partition, khi đó nên lưu bộ đếm tổng hợp riêng.

#### 4.0 Kiểm tra trước khi code

- `created_at` là **chuỗi ISO 8601 UTC** (xem Bước 1, 3).
- GSI `sentiment-created_at-index` phải project cả `product_id` (**All**), nếu là `KEYS_ONLY` thì thống kê theo sản phẩm sẽ thiếu `product_id`.
- Role Lambda cần `dynamodb:Query` trên **cả bảng và `table/.../index/*`**. Thiếu `index/*` là lỗi `AccessDenied` phổ biến nhất.

#### 4.1 Tạo Lambda `sentiment-reader`

Python 3.12, **arm64**, timeout 15 giây, 256 MB, handler `lambda_function.handler`. Biến môi trường: `TABLE_NAME=sentiment-results`, `IDX_PRODUCT=product_id-created_at-index`, `IDX_SENTIMENT=sentiment-created_at-index`, `ALLOWED_ORIGIN=*`.

Role `sentiment-reader-role`: `AWSLambdaBasicExecutionRole` + inline policy:

```json
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": ["dynamodb:Query"],
    "Resource": [
      "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/sentiment-results",
      "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/sentiment-results/index/*" ] }] }
```

![Tạo Lambda reader](/images/5-Workshop/step4/s4-01.png)
![Cấu hình reader](/images/5-Workshop/step4/s4-02.png)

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
    kwargs = {"ScanIndexForward": False}  # mới nhất trước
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
    # Filter áp dụng SAU Limit nên một trang có thể thiếu item -> lặp đến khi đủ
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
             for i in range(days)}  # điền sẵn ngày trống bằng 0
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
> Nếu dùng SAM, thêm `ReaderFunction` với `Policies: DynamoDBReadPolicy` (đã gồm `index/*`) và 3 event `Api` (`/reviews`, `/stats/products`, `/stats/trend`, `Auth: Authorizer: CognitoAuthorizer`), sau đó `sam build && sam deploy`.

#### 4.3 Test trong Lambda

Tạo các test event: `product-p001` (`{"path":"/reviews","queryStringParameters":{"product_id":"P001"}}`), `negative-reviews` (`{"path":"/reviews","queryStringParameters":{"sentiment":"NEGATIVE"}}`), `empty` (`{"path":"/reviews","queryStringParameters":null}`, mong đợi 400).

![Test product-p001](/images/5-Workshop/step4/s4-04.png)
![Kết quả product-p001](/images/5-Workshop/step4/s4-05.png)
![Test negative-reviews](/images/5-Workshop/step4/s4-06.png)
![Kết quả negative-reviews](/images/5-Workshop/step4/s4-07.png)
![Test empty](/images/5-Workshop/step4/s4-08.png)
![Kết quả empty (400)](/images/5-Workshop/step4/s4-09.png)

#### 4.4 API Gateway

Trong `sentiment-api` tạo các resource `/reviews`, `/stats/products`, `/stats/trend` (resource `/stats` cha), mỗi resource tạo method **GET**, Lambda proxy → `sentiment-reader`, Authorization = `cognito-authorizer`, bật CORS (OPTIONS không gắn authorizer). Sau đó **Deploy API** → `prod`.

![Cấp quyền DynamoDB](/images/5-Workshop/step4/s4-03.png)
![Authorizer và Stage](/images/5-Workshop/step4/s4-10.png)
![Cây Resources của API](/images/5-Workshop/step4/s4-11.png)
![Integration request trỏ tới sentiment-reader](/images/5-Workshop/step4/s4-12.png)

#### 4.5 Test bằng curl

```bash
API=https://<API_ID>.execute-api.ap-southeast-1.amazonaws.com/prod
TOKEN=<id token lấy từ Cognito như Bước 2>

curl -i "$API/reviews?sentiment=NEGATIVE"                                  # 401
curl -s -H "Authorization: $TOKEN" "$API/reviews?sentiment=NEGATIVE&limit=5"
curl -s -H "Authorization: $TOKEN" "$API/reviews?product_id=P001&sentiment=NEGATIVE"
curl -s -H "Authorization: $TOKEN" "$API/stats/products"
curl -s -H "Authorization: $TOKEN" "$API/stats/trend?days=7"
# Lỗi, phải trả 400
curl -s -H "Authorization: $TOKEN" "$API/reviews"
curl -s -H "Authorization: $TOKEN" "$API/reviews?sentiment=HAPPY"
curl -s -H "Authorization: $TOKEN" "$API/stats/trend?days=abc"
```

Cần xác nhận: tổng `total` ở `/stats/products` bằng số item thật trong bảng; `/stats/trend` có đủ `days` phần tử (ngày trống bằng 0); log JSON xuất hiện trong CloudWatch.

![Không token trả 401](/images/5-Workshop/step4/s4-13.png)
![Kết quả /reviews, /stats/products, /stats/trend](/images/5-Workshop/step4/s4-15.png)
![Các ca lỗi trả 400](/images/5-Workshop/step4/s4-16.png)

> [!WARNING]
> Khi chụp ảnh lệnh lấy token, **không để lộ mật khẩu và IdToken** trong ảnh. Ảnh đó đã bị loại khỏi workshop, hãy đổi mật khẩu user test nếu đã lỡ để lộ.

#### 4.6 Lỗi hay gặp (ghi vào `docs/troubleshooting-log.md`)

| Hiện tượng | Nguyên nhân |
|-----------|-------------|
| 500, log `AccessDeniedException ... index/...` | Thiếu quyền trên `index/*` |
| `/stats/products` ra `unknown` hoặc rỗng | GSI chưa project `product_id`, hoặc item cũ chưa có `product_id` |
| `/reviews` trả ít item hơn `limit` nhưng có `next_token` | Bình thường khi có filter, code đã lặp để bù |
| `Decimal is not JSON serializable` | Thiếu hàm `_default` trong `json.dumps` |
| Trend lệch ngày | `created_at` đang lưu giờ local thay vì UTC |
