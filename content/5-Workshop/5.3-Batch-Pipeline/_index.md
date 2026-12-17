---
title: "Batch Pipeline"
date: 2026-12-12
weight: 4
chapter: false
pre: " <b> 5.3. </b> "
---


```
Client → GET /upload-url (Cognito) → Lambda upload-url → presigned URL
Client → PUT CSV file → S3 (uploads/)
S3 Event → SQS queue → Lambda batch → BatchDetectSentiment (25 rows/call) → DynamoDB (batch write)
                         └─ fails 3 times → DLQ
```

Order of steps: S3 → SQS + DLQ → S3 Event → IAM roles → Lambda upload-url → API Gateway → Lambda batch + trigger → Test.

#### Part 1: S3 bucket

1. S3 → **Create bucket**: `sentiment-uploads-<ACCOUNT_ID>`, region ap-southeast-1, **Block all public access** enabled, encryption **SSE-S3** (Bucket Key enabled).
2. **Permissions → CORS** (change `*` to the CloudFront domain in Step 5):

```json
[{ "AllowedHeaders": ["*"], "AllowedMethods": ["PUT"], "AllowedOrigins": ["*"],
   "ExposeHeaders": ["ETag"], "MaxAgeSeconds": 3000 }]
```

3. **Management → Lifecycle rule** `expire-uploads`: prefix `uploads/`, expire current versions after 7 days (cost optimization, document this in Step 9).

![Create bucket](/images/5-Workshop/step3/s3-01.png)
![CORS and lifecycle](/images/5-Workshop/step3/s3-02.png)

#### Part 2: SQS queue and DLQ

1. **DLQ** `sentiment-batch-dlq`: Standard, retention 14 days.
2. **Main queue** `sentiment-batch-queue`: Standard, **visibility timeout 12 minutes** (6× the 120-second Lambda batch timeout), retention 4 days, **Dead-letter queue = sentiment-batch-dlq, Maximum receives = 3**.
3. **Access policy** of the main queue (allows S3 to send messages):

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

Keep the default SSE-SQS encryption (do not use a customer-managed KMS key; S3 will not be able to send messages if it lacks key permissions).

![SQS and DLQ](/images/5-Workshop/step3/s3-03.png)

#### Part 3: S3 Event → SQS

Bucket → **Properties → Event notifications → Create**: name `csv-uploaded`, prefix `uploads/`, suffix `.csv`, event **All object create events**, destination **SQS** `sentiment-batch-queue`.

If it reports `Unable to validate the following destination configurations`, re-check the Access policy in Part 2. When saved successfully, S3 sends an `s3:TestEvent` message; the batch Lambda ignores this message.

![S3 Event notification](/images/5-Workshop/step3/s3-04.png)

#### Part 4: IAM roles (2 roles)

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

![Two IAM roles](/images/5-Workshop/step3/s3-05.png)
![Inline policy](/images/5-Workshop/step3/s3-06.png)

#### Part 5: Lambda `sentiment-upload-url-fn`

Python 3.12, **arm64**, role `sentiment-upload-role`, timeout 10 seconds, 128 MB. Environment variables: `UPLOAD_BUCKET=sentiment-uploads-<ACCOUNT_ID>`, `ALLOWED_ORIGIN=*`.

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
EXPIRES = 300  # presigned URL expires after 5 minutes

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

The presigned URL only allows a single PUT operation to the exact key within 5 minutes, with `Content-Type: text/csv`; the client does not need AWS credentials.

![Create upload-url Lambda](/images/5-Workshop/step3/s3-07.png)
![Configuration and environment variables](/images/5-Workshop/step3/s3-08.png)
![Deploy code](/images/5-Workshop/step3/s3-09.png)

#### Part 6: API Gateway `GET /upload-url`

`sentiment-api` → **Create resource** `/upload-url` (enable CORS) → **Create method GET**, Lambda proxy → `sentiment-upload-url-fn` → Method request → Authorization = `cognito-authorizer` (do not attach to OPTIONS) → **Deploy API** (stage `prod`).

```
/
├── /analyze      OPTIONS, POST (cognito-authorizer)
└── /upload-url   OPTIONS, GET  (cognito-authorizer)
```

![API /upload-url](/images/5-Workshop/step3/s3-10.png)

#### Part 7: Lambda `sentiment-batch-fn`

Python 3.12, **arm64**, role `sentiment-batch-role`, timeout **2 minutes**, **512 MB**. Environment variables: `TABLE_NAME=sentiment-results`, `MAX_ROWS=5000`, `MAX_FILE_BYTES=5242880`.

```python
import csv, io, json, logging, os, re, time, uuid
from datetime import datetime, timezone
from decimal import Decimal
from urllib.parse import unquote_plus
import boto3
from botocore.config import Config

logger = logging.getLogger()
logger.setLevel(logging.INFO)
cfg = Config(retries={"max_attempts": 8, "mode": "adaptive"})  # retry with backoff
s3 = boto3.client("s3", config=cfg)
comprehend = boto3.client("comprehend", config=cfg)
table = boto3.resource("dynamodb", config=cfg).Table(os.environ["TABLE_NAME"])

MAX_TEXT_BYTES = 5000
MAX_FILE_BYTES = int(os.environ.get("MAX_FILE_BYTES", 5 * 1024 * 1024))
MAX_ROWS = int(os.environ.get("MAX_ROWS", 5000))
TTL_SECONDS = 30 * 24 * 3600
CHUNK = 25  # BatchDetectSentiment supports at most 25 texts per call
REQUIRED_COLUMNS = {"product_id", "text"}
PRODUCT_ID_PATTERN = re.compile(r"[A-Za-z0-9_-]{1,64}")


def emit_metrics(**m):
    """CloudWatch Embedded Metric Format."""
    print(json.dumps({"_aws": {"Timestamp": int(time.time() * 1000),
        "CloudWatchMetrics": [{"Namespace": "SentimentApp", "Dimensions": [[]],
                               "Metrics": [{"Name": k, "Unit": "Count"} for k in m]}]}, **m}))


def read_rows(bucket, key):
    """Return (valid rows, bad rows). Raise an error if the file is malformed (missing columns, too large, invalid encoding)."""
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
        line_no = count + 1  # line 1 is the header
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
    for line_no, reason in bad:  # only log line number + reason, do not log review content
        logger.warning(json.dumps({"event": "bad_row", "key": key, "line": line_no, "reason": reason}))
    now = int(time.time())
    created_at = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")  # ISO, matches GSI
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
                # deterministic id by (file, line) => reruns only overwrite, no duplicates (idempotent)
                "id": str(uuid.uuid5(uuid.NAMESPACE_URL, f"s3://{bucket}/{key}#{line_no}")),
                "product_id": pid, "text": txt, "sentiment": r["Sentiment"],
                "scores": {k.lower(): Decimal(str(round(v, 4))) for k, v in r["SentimentScore"].items()},
                "source": "batch", "source_file": key,
                "created_at": created_at, "expires_at": now + TTL_SECONDS,
            })
    with table.batch_writer(overwrite_by_pkeys=["id"]) as writer:  # auto-batches 25 items, retries UnprocessedItems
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
        if "Records" not in body:  # e.g., s3:TestEvent
            logger.info(json.dumps({"event": "skip_non_s3_message"}))
            continue
        for rec in body["Records"]:
            bucket = rec["s3"]["bucket"]["name"]
            key = unquote_plus(rec["s3"]["object"]["key"])
            try:
                process_object(bucket, key)
            except Exception as err:
                logger.error(json.dumps({"event": "batch_failed", "key": key, "error": str(err)}))
                raise  # let SQS retry; moves to DLQ after 3 attempts
```

**Design highlights:**

- **Idempotent:** `id` is generated via `uuid5(bucket + key + line number)`, so reprocessing the same file only overwrites the same item.
- **Skip invalid rows:** invalid `product_id`, empty text, or text over 5,000 bytes are skipped and logged with their line number.
- **Malformed files go to DLQ:** missing columns, oversized files, or invalid encoding will `raise`; SQS retries, and after 3 attempts moves the message to the DLQ.
- **Adaptive retries** handle `ThrottlingException` from Comprehend/DynamoDB.

**Attach SQS trigger:** Function → Configuration → **Triggers → Add trigger** → SQS `sentiment-batch-queue`, **Batch size 1**, **Maximum concurrency 2** (limits load on Comprehend), uncheck Report batch item failures.

![Lambda batch](/images/5-Workshop/step3/s3-11.png)

#### Part 8: Testing

Prepare PowerShell (reusing `$URL`, `$TOKEN` from Step 2):

```powershell
$BASE = $URL -replace '/analyze$',''
function Send-Csv($path) {
  $up = Invoke-RestMethod -Method Get -Uri "$BASE/upload-url" -Headers @{ Authorization = $TOKEN }
  Invoke-RestMethod -Method Put -Uri $up.upload_url -InFile $path -ContentType "text/csv"
  "Uploaded: $($up.key)"
}
```

Create 4 sample CSV files:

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

| File | Expected result |
|------|-----------------|
| `good.csv` | `batch_done` log: analyzed=5, failed=0 |
| `bad-rows.csv` | analyzed=2, failed=3, 3 `bad_row` entries (lines 3, 4, 5) |
| `big.csv` | analyzed=1000, `duration_ms` < 60,000 |
| `missing-column.csv` | Lambda fails, message moves to DLQ after 3 attempts |

Wait 5–15 seconds after each upload, then check `/aws/lambda/sentiment-batch-fn` logs (search for `batch_done`) and DynamoDB (filter `source = batch`).

**Test DLQ:** with a 12-minute visibility timeout, 3 attempts take ~24 minutes. For faster testing, temporarily change the visibility timeout to **2 minutes**, upload `missing-column.csv`, wait 6–7 minutes, then go to SQS → `sentiment-batch-dlq` → **Poll for messages**. **Remember to set it back to 12 minutes** after testing.

**Test idempotency:** create a test event for the batch Lambda using the real key of `good.csv`:

```json
{ "Records": [ { "messageId": "t1",
  "body": "{\"Records\":[{\"s3\":{\"bucket\":{\"name\":\"sentiment-uploads-<ACCOUNT_ID>\"},\"object\":{\"key\":\"uploads/XXXX/YYYY.csv\"}}}]}" } ] }
```

Count items with that `source_file` before and after running: the count stays unchanged (still 5).

![Upload valid CSV](/images/5-Workshop/step3/s3-12.png)
![Log batch_done and bad rows](/images/5-Workshop/step3/s3-13.png)
![Message in DLQ](/images/5-Workshop/step3/s3-14.png)
![Idempotency test](/images/5-Workshop/step3/s3-15.png)

#### Expected results

- [x] Valid CSVs are processed; invalid rows are skipped and logged.
- [x] CSV with missing columns goes to DLQ after 3 attempts.
- [x] Rerunning does not create duplicate records.
- [x] 1,000 rows are processed in under 1 minute.
