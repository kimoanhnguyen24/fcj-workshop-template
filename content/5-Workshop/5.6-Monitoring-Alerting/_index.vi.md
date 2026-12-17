---
title: "Giám sát và cảnh báo"
date: 2026-12-12
weight: 7
chapter: false
pre: " <b> 5.6. </b> "
---


Đây là điểm nhấn của đề tài: metric tùy chỉnh (EMF), alarm hạ tầng, alarm tỉ lệ review tiêu cực, cảnh báo chi phí, dashboard, CloudTrail và cảnh báo tức thời. Tất cả gửi về **SNS email**. Các lệnh dưới đây chạy trong **CloudShell** (region ap-southeast-1).

#### 6.0 Metric tùy chỉnh bằng CloudWatch EMF

Lambda `analyze` và `batch` in ra log JSON theo **Embedded Metric Format**, CloudWatch tự tạo metric trong namespace `SentimentApp` (không dimension):

| Metric | Nguồn | Ý nghĩa |
|--------|-------|---------|
| `ReviewsAnalyzed` | analyze, batch | số review đã phân tích |
| `NegativeReviews` | analyze, batch | số review tiêu cực |
| `AnalyzeLatency` | analyze | thời gian xử lý (ms) |
| `BatchRowsFailed` | batch | số dòng CSV lỗi |

Xem hàm `emit_metrics` ở [Bước 1](../5.1-core-backend/) và [Bước 3](../5.3-batch-pipeline/).

#### 6.1 SNS topic và đăng ký email

1. SNS → **Topics → Create topic**: type **Standard** (FIFO không gửi được email), tên `sentiment-alerts`. Ghi lại ARN `arn:aws:sns:ap-southeast-1:<ACCOUNT_ID>:sentiment-alerts`.
2. **Create subscription**: protocol **Email**, endpoint là email bạn đọc thường xuyên. Mở email **Subscription Confirmation** và bấm **Confirm subscription** (kiểm tra Spam). Trạng thái phải là **Confirmed**, nếu chưa confirm sẽ không nhận được cảnh báo nào.
3. **Publish message** để thử: subject `Test cảnh báo`, vài giây sau phải có email.

![Tạo topic](/images/5-Workshop/step6/s6-01.png)
![Subscription Confirmed](/images/5-Workshop/step6/s6-02.png)
![Email thử từ SNS](/images/5-Workshop/step6/s6-03.png)

> Che địa chỉ email và Account ID (trong đường link unsubscribe) trước khi đưa ảnh vào báo cáo.

#### 6.2 Log retention 7–14 ngày

Mặc định log group giữ log vĩnh viễn. Đặt 14 ngày cho tất cả log group của Lambda:

```bash
R=ap-southeast-1
aws logs describe-log-groups --region $R --query 'logGroups[].[logGroupName,retentionInDays]' --output table --no-cli-pager

for lg in $(aws logs describe-log-groups --region $R --log-group-name-prefix /aws/lambda/ \
            --query 'logGroups[].logGroupName' --output text --no-cli-pager); do
  echo "set 14 days: $lg"
  aws logs put-retention-policy --region $R --log-group-name "$lg" --retention-in-days 14 --no-cli-pager
done
```

Nếu API Gateway bật access log, đặt retention tương tự cho log group đó.

![Log retention](/images/5-Workshop/step6/s6-04.png)

#### 6.3 Alarm hạ tầng

```bash
R=ap-southeast-1
TOPIC=arn:aws:sns:ap-southeast-1:<ACCOUNT_ID>:sentiment-alerts

# Lambda errors và throttles (4 hàm x 2 = 8 alarm)
for fn in sentiment-analyze-fn sentiment-batch-fn sentiment-reader sentiment-upload-url-fn; do
  for m in Errors Throttles; do
    aws cloudwatch put-metric-alarm --region $R --alarm-name "sentiment-${fn#sentiment-}-${m,,}" \
      --namespace AWS/Lambda --metric-name $m --dimensions Name=FunctionName,Value=$fn \
      --statistic Sum --period 300 --evaluation-periods 1 --threshold 1 \
      --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
      --alarm-actions $TOPIC --no-cli-pager
  done
done

# API Gateway 5xx
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-api-5xx \
  --namespace AWS/ApiGateway --metric-name 5XXError \
  --dimensions Name=ApiName,Value=sentiment-api Name=Stage,Value=prod \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager

# API Gateway latency p95 > 2000 ms (khớp tiêu chí /analyze dưới 2 giây)
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-api-latency \
  --namespace AWS/ApiGateway --metric-name Latency \
  --dimensions Name=ApiName,Value=sentiment-api Name=Stage,Value=prod \
  --extended-statistic p95 --period 300 --evaluation-periods 2 --datapoints-to-alarm 2 --threshold 2000 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager

# DLQ có message
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-dlq-not-empty \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=sentiment-batch-dlq \
  --statistic Maximum --period 60 --evaluation-periods 1 --threshold 0 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager
```

Kiểm tra (phải thấy 11 alarm; trạng thái đầu `INSUFFICIENT_DATA` rồi chuyển `OK` là bình thường):

```bash
aws cloudwatch describe-alarms --region $R --alarm-name-prefix sentiment- \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output table --no-cli-pager
```

Thử gửi email bằng cách ép trạng thái:

```bash
aws cloudwatch set-alarm-state --region $R --alarm-name sentiment-dlq-not-empty \
  --state-value ALARM --state-reason "Test gui email" --no-cli-pager
```

![Danh sách alarm](/images/5-Workshop/step6/s6-05.png)
![Email alarm](/images/5-Workshop/step6/s6-06.png)

#### 6.4 Alarm tỉ lệ review tiêu cực (metric math)

Nếu một giờ chỉ có 1 review và nó tiêu cực thì tỉ lệ là 100%, alarm kêu oan. Vì vậy chỉ báo khi **đủ mẫu**: nếu tổng review trong cửa sổ < 5 thì coi tỉ lệ là 0.

```bash
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-negative-ratio-high \
  --alarm-description "Ti le review tieu cuc > 40% (can toi thieu 5 review/gio)" \
  --metrics '[
    {"Id":"neg","ReturnData":false,"MetricStat":{"Metric":{"Namespace":"SentimentApp","MetricName":"NegativeReviews"},"Period":3600,"Stat":"Sum"}},
    {"Id":"tot","ReturnData":false,"MetricStat":{"Metric":{"Namespace":"SentimentApp","MetricName":"ReviewsAnalyzed"},"Period":3600,"Stat":"Sum"}},
    {"Id":"ratio","Expression":"IF(tot >= 5, 100 * neg / tot, 0)","Label":"NegativePercent","ReturnData":true}
  ]' \
  --evaluation-periods 1 --datapoints-to-alarm 1 --threshold 40 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager

# Tùy chọn: dòng CSV lỗi
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-batch-rows-failed \
  --namespace SentimentApp --metric-name BatchRowsFailed \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 10 \
  --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager
```

Ý nghĩa: trong mỗi cửa sổ 1 giờ, nếu có ít nhất 5 review và hơn 40% tiêu cực thì gửi email. Ngưỡng 40% và mẫu tối thiểu 5 là số tự chọn cho lab, ghi lý do vào báo cáo.

**Test thật:** trên web bấm **Phân tích** khoảng 6 lần với câu tiêu cực (ví dụ `Terrible product, waste of money`), đợi 5–10 phút. Cách này chứng minh cả chuỗi từ review thật đến email. (Ép trạng thái bằng `set-alarm-state` chỉ kiểm tra được đường gửi email.)

![Alarm tỉ lệ tiêu cực](/images/5-Workshop/step6/s6-07.png)
![Gửi review tiêu cực trên web](/images/5-Workshop/step6/s6-11.png)

#### 6.5 Cảnh báo chi phí (Budget → SNS)

Billing → Budgets → mở budget 10 USD ở Bước 0, kiểm tra ngưỡng 50% / 80% và nơi nhận. Nếu muốn gửi qua SNS, thêm statement vào **Access policy** của topic `sentiment-alerts`:

```json
{
  "Sid": "AllowBudgetsPublish",
  "Effect": "Allow",
  "Principal": { "Service": "budgets.amazonaws.com" },
  "Action": "SNS:Publish",
  "Resource": "arn:aws:sns:ap-southeast-1:<ACCOUNT_ID>:sentiment-alerts",
  "Condition": { "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" } }
}
```

rồi gắn ARN topic vào alert của Budget.

![Budget alert](/images/5-Workshop/step6/s6-08.png)

#### 6.6 CloudWatch Dashboard `sentiment-dashboard`

```bash
cat > dash.json << 'EOF'
{
  "widgets": [
    {"type":"metric","x":0,"y":0,"width":8,"height":6,"properties":{
      "title":"Reviews analyzed vs negative (5 phut)","region":"ap-southeast-1","view":"timeSeries","stat":"Sum","period":300,
      "metrics":[["SentimentApp","ReviewsAnalyzed"],["SentimentApp","NegativeReviews"]]}},
    {"type":"metric","x":8,"y":0,"width":8,"height":6,"properties":{
      "title":"Ti le review tieu cuc (%)","region":"ap-southeast-1","view":"timeSeries","period":3600,
      "metrics":[
        ["SentimentApp","NegativeReviews",{"id":"neg","stat":"Sum","visible":false}],
        ["SentimentApp","ReviewsAnalyzed",{"id":"tot","stat":"Sum","visible":false}],
        [{"expression":"IF(tot>=5,100*neg/tot,0)","label":"NegativePercent","id":"ratio"}]],
      "yAxis":{"left":{"min":0,"max":100}},
      "annotations":{"horizontal":[{"label":"Nguong 40%","value":40}]}}},
    {"type":"metric","x":16,"y":0,"width":8,"height":6,"properties":{
      "title":"AnalyzeLatency (ms)","region":"ap-southeast-1","view":"timeSeries","period":300,
      "metrics":[["SentimentApp","AnalyzeLatency",{"stat":"Average"}],["SentimentApp","AnalyzeLatency",{"stat":"p95"}]],
      "annotations":{"horizontal":[{"label":"Muc tieu 2s","value":2000}]}}},
    {"type":"metric","x":0,"y":6,"width":8,"height":6,"properties":{
      "title":"Lambda Errors","region":"ap-southeast-1","view":"timeSeries","stat":"Sum","period":300,
      "metrics":[["AWS/Lambda","Errors","FunctionName","sentiment-analyze-fn"],["...","sentiment-batch-fn"],["...","sentiment-reader"],["...","sentiment-upload-url-fn"]]}},
    {"type":"metric","x":8,"y":6,"width":8,"height":6,"properties":{
      "title":"API Gateway: 4XX / 5XX","region":"ap-southeast-1","view":"timeSeries","stat":"Sum","period":300,
      "metrics":[["AWS/ApiGateway","5XXError","ApiName","sentiment-api","Stage","prod"],[".","4XXError",".",".",".","."]]}},
    {"type":"metric","x":16,"y":6,"width":8,"height":6,"properties":{
      "title":"API Gateway Latency (p95)","region":"ap-southeast-1","view":"timeSeries","stat":"p95","period":300,
      "metrics":[["AWS/ApiGateway","Latency","ApiName","sentiment-api","Stage","prod"]]}},
    {"type":"metric","x":0,"y":12,"width":8,"height":6,"properties":{
      "title":"SQS: hang doi va DLQ","region":"ap-southeast-1","view":"timeSeries","stat":"Maximum","period":60,
      "metrics":[["AWS/SQS","ApproximateNumberOfMessagesVisible","QueueName","sentiment-batch-queue"],["...","sentiment-batch-dlq"]]}},
    {"type":"metric","x":8,"y":12,"width":8,"height":6,"properties":{
      "title":"Dong CSV loi (batch)","region":"ap-southeast-1","view":"timeSeries","stat":"Sum","period":300,
      "metrics":[["SentimentApp","BatchRowsFailed"]]}},
    {"type":"alarm","x":16,"y":12,"width":8,"height":6,"properties":{
      "title":"Trang thai alarm",
      "alarms":[
        "arn:aws:cloudwatch:ap-southeast-1:<ACCOUNT_ID>:alarm:sentiment-negative-ratio-high",
        "arn:aws:cloudwatch:ap-southeast-1:<ACCOUNT_ID>:alarm:sentiment-api-5xx",
        "arn:aws:cloudwatch:ap-southeast-1:<ACCOUNT_ID>:alarm:sentiment-api-latency",
        "arn:aws:cloudwatch:ap-southeast-1:<ACCOUNT_ID>:alarm:sentiment-dlq-not-empty",
        "arn:aws:cloudwatch:ap-southeast-1:<ACCOUNT_ID>:alarm:sentiment-batch-rows-failed",
        "arn:aws:cloudwatch:ap-southeast-1:<ACCOUNT_ID>:alarm:sentiment-analyze-fn-errors",
        "arn:aws:cloudwatch:ap-southeast-1:<ACCOUNT_ID>:alarm:sentiment-batch-fn-errors"]}}
  ]
}
EOF
aws cloudwatch put-dashboard --region $R --dashboard-name sentiment-dashboard --dashboard-body file://dash.json --no-cli-pager
```

Thành công in `"DashboardValidationMessages": []`. Mở CloudWatch → Dashboards → `sentiment-dashboard`, chọn khoảng thời gian 3h hoặc 1d. Ba dashboard đầu tiên của mỗi account miễn phí.

**Nhận xét mẫu khi đọc dashboard:** `AnalyzeLatency` ~134 ms, API Gateway p95 đỉnh ~916 ms, đều dưới mục tiêu 2 giây; widget DLQ phản ánh các message từ lần test CSV lỗi ở Bước 3 (xử lý: kiểm tra message rồi **Purge** DLQ). Ghi mục này vào `docs/troubleshooting-log.md`.

![Dashboard tổng hợp](/images/5-Workshop/step6/s6-09.png)
![Dashboard sau khi có dữ liệu](/images/5-Workshop/step6/s6-10.png)

#### 6.7 Bật CloudTrail

```bash
aws cloudtrail describe-trails --region $R --no-cli-pager   # đã có trail chưa?
```

Nếu rỗng: CloudTrail → **Create trail**: tên `sentiment-trail`, bucket S3 mới `sentiment-cloudtrail-<ACCOUNT_ID>`, **Log file validation bật**, CloudWatch Logs tắt, chỉ **Management events (Read + Write)** (không bật Data events/Insights vì tốn tiền). Management events của trail đầu tiên mỗi region miễn phí.

```bash
aws cloudtrail get-trail-status --region $R --name sentiment-trail --query '[IsLogging,LatestDeliveryTime]' --no-cli-pager
```

`IsLogging` phải là `true`. Tùy chọn: lifecycle rule xóa log trong bucket CloudTrail sau 30 ngày. Chụp trang trail (Logging) và **Event history** có sự kiện gần đây (ví dụ `PutMetricAlarm`, `PutDashboard`).

#### 6.8 Cảnh báo tức thời: review có điểm Negative > 0.9

Luồng: `DynamoDB Streams → Lambda sentiment-instant-alert → SNS → Email`. Chỉ áp dụng cho review có `source = realtime` (nhập qua `/analyze`); review từ CSV (`source = batch`) đã có alarm tỉ lệ.

**6.8.1 Bật Stream cho bảng**

```bash
R=ap-southeast-1
aws dynamodb update-table --region $R --table-name sentiment-results \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_IMAGE \
  --no-cli-pager --query 'TableDescription.StreamSpecification'

aws dynamodb describe-table --region $R --table-name sentiment-results \
  --query 'Table.LatestStreamArn' --output text --no-cli-pager     # copy ARN này
```

**6.8.2 Lambda `sentiment-instant-alert`** (Python 3.12, timeout 10 giây, biến `TOPIC_ARN`, `THRESHOLD=0.9`):

```python
import os, json, boto3

sns = boto3.client("sns")
TOPIC = os.environ["TOPIC_ARN"]
THRESHOLD = float(os.environ.get("THRESHOLD", "0.9"))


def lambda_handler(event, _ctx):
    records = event.get("Records", [])
    sent = 0
    for rec in records:
        if rec.get("eventName") != "INSERT":
            continue
        img = rec["dynamodb"].get("NewImage", {})
        if img.get("source", {}).get("S") != "realtime":
            continue
        try:
            neg = float(img["scores"]["M"]["negative"]["N"])
        except KeyError:
            continue
        if neg <= THRESHOLD:
            continue
        pid = img.get("product_id", {}).get("S", "?")
        text = img.get("text", {}).get("S", "")[:500]
        sns.publish(TopicArn=TOPIC,
                    Subject=f"Canh bao review tieu cuc ({pid}, {neg:.2f})"[:100],
                    Message=f"San pham: {pid}\nDiem tieu cuc: {neg:.4f} (nguong {THRESHOLD})\nNoi dung: {text}")
        sent += 1
    print(json.dumps({"event": "instant_alert", "records": len(records), "sent": sent}))
    return {"sent": sent}
```

**6.8.3 Quyền:** gắn `AWSLambdaDynamoDBExecutionRole` (đọc Stream) và inline policy `alert-sns-publish`:

```json
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": "sns:Publish",
    "Resource": "arn:aws:sns:ap-southeast-1:<ACCOUNT_ID>:sentiment-alerts" }] }
```

**6.8.4 Nối Stream vào Lambda kèm bộ lọc `source = realtime`:**

```bash
aws lambda create-event-source-mapping --region $R --function-name sentiment-instant-alert \
  --event-source-arn <STREAM_ARN> --starting-position LATEST --batch-size 10 --maximum-retry-attempts 2 \
  --filter-criteria '{"Filters":[{"Pattern":"{\"eventName\":[\"INSERT\"],\"dynamodb\":{\"NewImage\":{\"source\":{\"S\":[\"realtime\"]}}}}"}]}' \
  --no-cli-pager --query '[UUID,State]'

aws lambda list-event-source-mappings --region $R --function-name sentiment-instant-alert \
  --query 'EventSourceMappings[].[State,StateTransitionReason]' --no-cli-pager   # phải là Enabled
```

Test: trên web nhập `Terrible product, waste of money, I want a refund`, vài giây sau nhận email `Canh bao review tieu cuc`.

![Bật Stream](/images/5-Workshop/step6/s6-22.png)
![ARN của Stream](/images/5-Workshop/step6/s6-23.png)
![Lambda instant-alert](/images/5-Workshop/step6/s6-24.png)
![Quyền cho Lambda](/images/5-Workshop/step6/s6-25.png)
![Event source mapping](/images/5-Workshop/step6/s6-26.png)
![Email cảnh báo tức thời](/images/5-Workshop/step6/s6-27.png)
![Chi tiết email](/images/5-Workshop/step6/s6-28.png)

#### 6.9 Minh chứng bổ sung trên giao diện web

Các ảnh dưới đây chụp từ frontend khi test cảnh báo và biểu đồ:

![Phân tích một review](/images/5-Workshop/step6/s6-12.png)
![Kết quả phân tích](/images/5-Workshop/step6/s6-13.png)
![Bảng review tiêu cực](/images/5-Workshop/step6/s6-14.png)
![Biểu đồ xu hướng 30 ngày](/images/5-Workshop/step6/s6-15.png)
![Biểu đồ theo sản phẩm](/images/5-Workshop/step6/s6-16.png)
![Dashboard web](/images/5-Workshop/step6/s6-17.png)

**CSV 1.000 review xử lý trong ~15 giây** (đạt tiêu chí dưới 1 phút): upload `reviews1000.csv` rồi đếm số item mới theo `created_at`:

![Upload 1000 review](/images/5-Workshop/step6/s6-18.png)
![Tiến trình xử lý](/images/5-Workshop/step6/s6-19.png)
![Log batch_done](/images/5-Workshop/step6/s6-20.png)
![Kết quả 1000/1000](/images/5-Workshop/step6/s6-21.png)

> [!WARNING]
> Một số ảnh chụp CloudShell có Account ID trong tên bucket và ID user Cognito. Che các thông tin này trước khi công khai.

#### Kết quả cần có

- [x] Metric EMF `ReviewsAnalyzed`, `NegativeReviews`, `AnalyzeLatency` (+ `BatchRowsFailed`).
- [x] 11 alarm hạ tầng + alarm tỉ lệ tiêu cực, tất cả gửi SNS email; Budget cảnh báo chi phí.
- [x] Dashboard `sentiment-dashboard`, log retention 14 ngày, CloudTrail đang Logging.
- [x] Email tức thời khi điểm Negative > 0.9.
