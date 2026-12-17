---
title: "Batch pipeline"
date: 2026-12-12
weight: 4
chapter: false
pre: " <b> 5.3. </b> "
---


```
Client → GET /upload-url (Cognito) → Lambda upload-url → presigned URL
Client → PUT file CSV → S3 (uploads/)
S3 Event → SQS queue → Lambda batch → BatchDetectSentiment (25 dòng/lần) → DynamoDB (batch write)
                         └─ lỗi 3 lần → DLQ
```

Thứ tự làm: S3 → SQS + DLQ → S3 Event → IAM role → Lambda upload-url → API Gateway → Lambda batch + trigger → Test.

#### Phần 1: S3 bucket

1. S3 → **Create bucket**: `sentiment-uploads-<ACCOUNT_ID>`, region ap-southeast-1, **Block all public access** bật, mã hóa **SSE-S3** (Bucket Key bật).
2. **Permissions → CORS** (đổi `*` sang domain CloudFront ở Bước 5):

```json
[{ "AllowedHeaders": ["*"], "AllowedMethods": ["PUT"], "AllowedOrigins": ["*"],
   "ExposeHeaders": ["ETag"], "MaxAgeSeconds": 3000 }]
```

3. **Management → Lifecycle rule** `expire-uploads`: prefix `uploads/`, expire current versions sau 7 ngày (tối ưu chi phí, ghi vào Bước 9).

![Tạo bucket](/images/5-Workshop/step3/s3-01.png)
![CORS và lifecycle](/images/5-Workshop/step3/s3-02.png)

#### Phần 2: SQS queue và DLQ

1. **DLQ** `sentiment-batch-dlq`: Standard, retention 14 ngày.
2. **Queue chính** `sentiment-batch-queue`: Standard, **visibility timeout 12 phút** (gấp 6 lần timeout Lambda batch 120 giây), retention 4 ngày, **Dead-letter queue = sentiment-batch-dlq, Maximum receives = 3**.
3. **Access policy** của queue chính (cho phép S3 gửi message):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowS3SendMessage",
    "Effect": "Allow",
    "Principal": { "Service": "s3.amazonaws.com" },
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:ap-southeast-1:<ACCOUNT_ID>:sentiment-batch-queue",
    "Condition": {
      "ArnEquals": { "aws:SourceArn": "arn:aws:s3:::sentiment-uploads-<ACCOUNT_ID>" },
      "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" }
    }
  }]
}
```

Giữ mã hóa mặc định SSE-SQS (đừng dùng KMS key tự quản, S3 sẽ không gửi được nếu thiếu quyền key).

![SQS và DLQ](/images/5-Workshop/step3/s3-03.png)

#### Phần 3: S3 Event → SQS

Bucket → **Properties → Event notifications → Create**: tên `csv-uploaded`, prefix `uploads/`, suffix `.csv`, event **All object create events**, destination **SQS** `sentiment-batch-queue`.

Nếu báo `Unable to validate the following destination configurations`, kiểm tra lại Access policy ở Phần 2. Khi lưu thành công S3 gửi một message `s3:TestEvent`, Lambda batch bỏ qua message này.

![S3 Event notification](/images/5-Workshop/step3/s3-04.png)

#### Phần 4: IAM role (2 role)

**`sentiment-upload-role`**: `AWSLambdaBasicExecutionRole` + inline `upload-s3-put`:

```json
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::sentiment-uploads-<ACCOUNT_ID>/uploads/*" }] }
```

**`sentiment-batch-role`**: `AWSLambdaBasicExecutionRole` + `AWSLambdaSQSQueueExecutionRole` + inline `batch-permissions`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::sentiment-uploads-<ACCOUNT_ID>/uploads/*" },
    { "Effect": "Allow", "Action": "comprehend:BatchDetectSentiment", "Resource": "*" },
    { "Effect": "Allow", "Action": ["dynamodb:BatchWriteItem", "dynamodb:PutItem"],
      "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/sentiment-results" }
  ]
}
```

![Hai IAM role](/images/5-Workshop/step3/s3-05.png)
![Inline policy](/images/5-Workshop/step3/s3-06.png)

#### Phần 5: Lambda `sentiment-upload-url-fn`

Python 3.12, **arm64**, role `sentiment-upload-role`, timeout 10 giây, 128 MB. Biến môi trường: `UPLOAD_BUCKET=sentiment-uploads-<ACCOUNT_ID>`, `ALLOWED_ORIGIN=*`.

```python
import json, logging, os, uuid
import boto3
from botocore.config import Config
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger()
logger.setLevel(logging.INFO)
REGION = os.environ.get("AWS_REGION", "ap-southeast-1")
BUCKET = os.environ["UPLOAD_BUCKET"]
ORIGIN = os.environ.get("ALLOWED_ORIGIN", "*")
EXPIRES = 300  # presigned URL hết hạn sau 5 phút

s3 = boto3.client("s3", region_name=REGION,
                  endpoint_url=f"https://s3.{REGION}.amazonaws.com",
                  config=Config(signature_version="s3v4"))


def resp(status, body):
    return {"statusCode": status,
            "headers": {"Content-Type": "application/json", "Access-Control-Allow-Origin": ORIGIN},
            "body": json.dumps(body)}


def lambda_handler(event, context):
    claims = ((event.get("requestContext") or {}).get("authorizer") or {}).get("claims") or {}
    user = claims.get("sub", "anonymous")
    key = f"uploads/{user}/{uuid.uuid4()}.csv"
    try:
        url = s3.generate_presigned_url(
            "put_object",
            Params={"Bucket": BUCKET, "Key": key, "ContentType": "text/csv"},
            ExpiresIn=EXPIRES, HttpMethod="PUT")
    except (ClientError, BotoCoreError) as err:
        logger.error(json.dumps({"event": "presign_error", "error": str(err)}))
        return resp(500, {"error": "Internal error"})
    logger.info(json.dumps({"event": "presigned", "key": key}))
    return resp(200, {"upload_url": url, "key": key, "method": "PUT",
                      "content_type": "text/csv", "expires_in": EXPIRES})
```

Presigned URL chỉ cho phép đúng một thao tác PUT vào đúng key trong 5 phút, với `Content-Type: text/csv`; client không cần credentials AWS.

![Tạo Lambda upload-url](/images/5-Workshop/step3/s3-07.png)
![Cấu hình và biến môi trường](/images/5-Workshop/step3/s3-08.png)
![Deploy code](/images/5-Workshop/step3/s3-09.png)

#### Phần 6: API Gateway `GET /upload-url`

`sentiment-api` → **Create resource** `/upload-url` (bật CORS) → **Create method GET**, Lambda proxy → `sentiment-upload-url-fn` → Method request → Authorization = `cognito-authorizer` (không gắn vào OPTIONS) → **Deploy API** (stage `prod`).

```
/
├── /analyze      OPTIONS, POST (cognito-authorizer)
└── /upload-url   OPTIONS, GET  (cognito-authorizer)
```

![API /upload-url](/images/5-Workshop/step3/s3-10.png)

#### Phần 7: Lambda `sentiment-batch-fn`

Python 3.12, **arm64**, role `sentiment-batch-role`, timeout **2 phút**, **512 MB**. Biến môi trường: `TABLE_NAME=sentiment-results`, `MAX_ROWS=5000`, `MAX_FILE_BYTES=5242880`.

```python
import csv, io, json, logging, os, re, time, uuid
from datetime import datetime, timezone
from decimal import Decimal
from urllib.parse import unquote_plus
import boto3
from botocore.config import Config

logger = logging.getLogger()
logger.setLevel(logging.INFO)
cfg = Config(retries={"max_attempts": 8, "mode": "adaptive"})  # retry có backoff
s3 = boto3.client("s3", config=cfg)
comprehend = boto3.client("comprehend", config=cfg)
table = boto3.resource("dynamodb", config=cfg).Table(os.environ["TABLE_NAME"])

MAX_TEXT_BYTES = 5000
MAX_FILE_BYTES = int(os.environ.get("MAX_FILE_BYTES", 5 * 1024 * 1024))
MAX_ROWS = int(os.environ.get("MAX_ROWS", 5000))
TTL_SECONDS = 30 * 24 * 3600
CHUNK = 25  # BatchDetectSentiment tối đa 25 văn bản mỗi lần
REQUIRED_COLUMNS = {"product_id", "text"}
PRODUCT_ID_PATTERN = re.compile(r"[A-Za-z0-9_-]{1,64}")


def emit_metrics(**m):
    """CloudWatch Embedded Metric Format."""
    print(json.dumps({"_aws": {"Timestamp": int(time.time() * 1000),
        "CloudWatchMetrics": [{"Namespace": "SentimentApp", "Dimensions": [[]],
                               "Metrics": [{"Name": k, "Unit": "Count"} for k in m]}]}, **m}))


def read_rows(bucket, key):
    """Trả về (dòng hợp lệ, dòng lỗi). Ném lỗi nếu file hỏng (thiếu cột, quá lớn, sai encoding)."""
    head = s3.head_object(Bucket=bucket, Key=key)
    if head["ContentLength"] > MAX_FILE_BYTES:
        raise ValueError(f"File too large: {head['ContentLength']} bytes")
    text = s3.get_object(Bucket=bucket, Key=key)["Body"].read().decode("utf-8-sig")
    reader = csv.DictReader(io.StringIO(text))
    reader.fieldnames = [(h or "").strip().lower() for h in (reader.fieldnames or [])]
    if not REQUIRED_COLUMNS.issubset(set(reader.fieldnames)):
        raise ValueError(f"CSV must have columns: {sorted(REQUIRED_COLUMNS)}; got {reader.fieldnames}")
    valid, bad = [], []
    for count, row in enumerate(reader, start=1):
        line_no = count + 1  # dòng 1 là header
        if count > MAX_ROWS:
            raise ValueError(f"Too many rows (max {MAX_ROWS})")
        pid = (row.get("product_id") or "").strip()
        txt = (row.get("text") or "").strip()
        if not PRODUCT_ID_PATTERN.fullmatch(pid):
            bad.append((line_no, "invalid product_id"))
        elif not txt:
            bad.append((line_no, "empty text"))
        elif len(txt.encode("utf-8")) > MAX_TEXT_BYTES:
            bad.append((line_no, f"text exceeds {MAX_TEXT_BYTES} bytes"))
        else:
            valid.append((line_no, pid, txt))
    return valid, bad


def process_object(bucket, key):
    started = time.time()
    valid, bad = read_rows(bucket, key)
    for line_no, reason in bad:  # chỉ log số dòng + lý do, không log nội dung review
        logger.warning(json.dumps({"event": "bad_row", "key": key, "line": line_no, "reason": reason}))
    now = int(time.time())
    created_at = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")  # ISO, khớp GSI
    items, failed = [], len(bad)
    for i in range(0, len(valid), CHUNK):
        chunk = valid[i:i + CHUNK]
        res = comprehend.batch_detect_sentiment(TextList=[t for _, _, t in chunk], LanguageCode="en")
        for err in res.get("ErrorList", []):
            failed += 1
            logger.warning(json.dumps({"event": "comprehend_row_error", "key": key,
                                       "line": chunk[err["Index"]][0],
                                       "code": err.get("ErrorCode"), "message": err.get("ErrorMessage")}))
        for r in res["ResultList"]:
            line_no, pid, txt = chunk[r["Index"]]
            items.append({
                # id cố định theo (file, dòng) => chạy lại chỉ ghi đè, không tạo trùng (idempotent)
                "id": str(uuid.uuid5(uuid.NAMESPACE_URL, f"s3://{bucket}/{key}#{line_no}")),
                "product_id": pid, "text": txt, "sentiment": r["Sentiment"],
                "scores": {k.lower(): Decimal(str(round(v, 4))) for k, v in r["SentimentScore"].items()},
                "source": "batch", "source_file": key,
                "created_at": created_at, "expires_at": now + TTL_SECONDS,
            })
    with table.batch_writer(overwrite_by_pkeys=["id"]) as writer:  # tự chia 25 item, retry UnprocessedItems
        for item in items:
            writer.put_item(Item=item)
    negative = sum(1 for it in items if it["sentiment"] == "NEGATIVE")
    summary = {"event": "batch_done", "key": key, "total_rows": len(valid) + len(bad),
               "analyzed": len(items), "failed": failed, "negative": negative,
               "duration_ms": int((time.time() - started) * 1000)}
    logger.info(json.dumps(summary))
    emit_metrics(ReviewsAnalyzed=len(items), NegativeReviews=negative, BatchRowsFailed=failed)
    return summary


def lambda_handler(event, context):
    for record in event["Records"]:
        body = json.loads(record["body"])
        if "Records" not in body:  # ví dụ s3:TestEvent
            logger.info(json.dumps({"event": "skip_non_s3_message"}))
            continue
        for rec in body["Records"]:
            bucket = rec["s3"]["bucket"]["name"]
            key = unquote_plus(rec["s3"]["object"]["key"])
            try:
                process_object(bucket, key)
            except Exception as err:
                logger.error(json.dumps({"event": "batch_failed", "key": key, "error": str(err)}))
                raise  # để SQS gửi lại; sau 3 lần vào DLQ
```

**Điểm thiết kế:**

- **Idempotent:** `id` sinh bằng `uuid5(bucket + key + số dòng)`, xử lý lại cùng file chỉ ghi đè cùng item.
- **Bỏ qua dòng lỗi:** `product_id` sai, text rỗng, quá 5.000 byte bị bỏ qua và ghi log kèm số dòng.
- **File hỏng vào DLQ:** thiếu cột, quá lớn, sai encoding sẽ `raise`; SQS thử lại, đủ 3 lần chuyển sang DLQ.
- **Retry adaptive** xử lý `ThrottlingException` từ Comprehend/DynamoDB.

**Gắn trigger SQS:** Function → Configuration → **Triggers → Add trigger** → SQS `sentiment-batch-queue`, **Batch size 1**, **Maximum concurrency 2** (giới hạn tải lên Comprehend), bỏ tích Report batch item failures.

![Lambda batch](/images/5-Workshop/step3/s3-11.png)

#### Phần 8: Test

Chuẩn bị PowerShell (đã có `$URL`, `$TOKEN` từ Bước 2):

```powershell
$BASE = $URL -replace '/analyze$',''
function Send-Csv($path) {
  $up = Invoke-RestMethod -Method Get -Uri "$BASE/upload-url" -Headers @{ Authorization = $TOKEN }
  Invoke-RestMethod -Method Put -Uri $up.upload_url -InFile $path -ContentType "text/csv"
  "Uploaded: $($up.key)"
}
```

Tạo 4 file CSV mẫu:

```powershell
@("product_id,text",
  "P001,I love this product and it works great",
  "P001,Terrible quality and it broke after one day",
  "P002,The package arrived on Tuesday",
  "P002,The battery life is amazing but the screen scratches easily",
  "P003,Absolutely fantastic service and fast delivery") | Set-Content good.csv -Encoding UTF8

$long = "a" * 5100
@("product_id,text","P001,Great phone","P001,","P 001,Invalid product id here",
  "P002,$long","P002,Worst purchase ever") | Set-Content bad-rows.csv -Encoding UTF8

@("product_id,review","P001,Nice item") | Set-Content missing-column.csv -Encoding UTF8

$lines = @("product_id,text")
1..1000 | % { $lines += "P00$($_ % 5),This is review number $_ and I really like it" }
$lines | Set-Content big.csv -Encoding UTF8
```

| File | Kết quả kỳ vọng |
|------|-----------------|
| `good.csv` | log `batch_done`: analyzed=5, failed=0 |
| `bad-rows.csv` | analyzed=2, failed=3, 3 dòng `bad_row` (dòng 3, 4, 5) |
| `big.csv` | analyzed=1000, `duration_ms` < 60.000 |
| `missing-column.csv` | Lambda lỗi, sau 3 lần message vào DLQ |

Chờ 5–15 giây sau mỗi lần upload, kiểm tra log `/aws/lambda/sentiment-batch-fn` (tìm `batch_done`) và DynamoDB (filter `source = batch`).

**Test DLQ:** với visibility timeout 12 phút, 3 lần thử mất ~24 phút. Để test nhanh, tạm đổi visibility timeout thành **2 phút**, upload `missing-column.csv`, chờ 6–7 phút rồi vào SQS → `sentiment-batch-dlq` → **Poll for messages**. **Nhớ trả về 12 phút** sau khi test.

**Test idempotent:** tạo test event cho Lambda batch với key thật của `good.csv`:

```json
{ "Records": [ { "messageId": "t1",
  "body": "{\"Records\":[{\"s3\":{\"bucket\":{\"name\":\"sentiment-uploads-<ACCOUNT_ID>\"},\"object\":{\"key\":\"uploads/XXXX/YYYY.csv\"}}}]}" } ] }
```

Đếm item có `source_file` đó trước và sau khi chạy: số lượng không đổi (vẫn 5).

![Upload CSV đúng](/images/5-Workshop/step3/s3-12.png)
![Log batch_done và dòng lỗi](/images/5-Workshop/step3/s3-13.png)
![Message trong DLQ](/images/5-Workshop/step3/s3-14.png)
![Test idempotent](/images/5-Workshop/step3/s3-15.png)

#### Kết quả cần có

- [x] CSV đúng được xử lý, dòng lỗi bị bỏ qua và có log.
- [x] CSV thiếu cột vào DLQ sau 3 lần.
- [x] Chạy lại không tạo bản trùng.
- [x] 1.000 dòng xử lý dưới 1 phút.
