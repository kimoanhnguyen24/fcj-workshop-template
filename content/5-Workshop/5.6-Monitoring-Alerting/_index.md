---
title: "Monitoring and Alerting"
date: 2026-12-12
weight: 7
chapter: false
pre: " <b> 5.6. </b> "
---


This is the highlight of the project: custom metrics (EMF), infrastructure alarms, a negative review ratio alarm, cost alerts, a dashboard, CloudTrail, and instant alerts. Everything sends notifications to **SNS email**. The commands below run in **CloudShell** (region ap-southeast-1).

#### 6.0 Custom metrics with CloudWatch EMF

The `analyze` and `batch` Lambdas print JSON logs in **Embedded Metric Format**, and CloudWatch automatically creates metrics in the `SentimentApp` namespace (without dimensions):

| Metric | Source | Meaning |
|--------|--------|---------|
| `ReviewsAnalyzed` | analyze, batch | number of analyzed reviews |
| `NegativeReviews` | analyze, batch | number of negative reviews |
| `AnalyzeLatency` | analyze | processing time (ms) |
| `BatchRowsFailed` | batch | number of failed CSV rows |

See the `emit_metrics` function in [Step 1](../5.1-core-backend/) and [Step 3](../5.3-batch-pipeline/).

#### 6.1 SNS topic and email subscription

1. SNS → **Topics → Create topic**: type **Standard** (FIFO cannot send emails), name `sentiment-alerts`. Note down the ARN `arn:aws:sns:ap-southeast-1:<ACCOUNT_ID>:sentiment-alerts`.
2. **Create subscription**: protocol **Email**, endpoint is an email address you check regularly. Open the **Subscription Confirmation** email and click **Confirm subscription** (check Spam). The status must be **Confirmed**; if unconfirmed, you will not receive any alerts.
3. **Publish message** to test: subject `Test cảnh báo`, and an email should arrive a few seconds later.

![Create topic](/images/5-Workshop/step6/s6-01.png)
![Subscription Confirmed](/images/5-Workshop/step6/s6-02.png)
![Test email from SNS](/images/5-Workshop/step6/s6-03.png)

> Redact your email address and Account ID (in the unsubscribe link) before including screenshots in your report.

#### 6.2 Log retention of 7–14 days

By default, log groups retain logs indefinitely. Set 14 days for all Lambda log groups:

```bash
R=ap-southeast-1
aws logs describe-log-groups --region $R --query 'logGroups[].[logGroupName,retentionInDays]' --output table --no-cli-pager

for lg in $(aws logs describe-log-groups --region $R --log-group-name-prefix /aws/lambda/ \
            --query 'logGroups[].logGroupName' --output text --no-cli-pager); do
  echo "set 14 days: $lg"
  aws logs put-retention-policy --region $R --log-group-name "$lg" --retention-in-days 14 --no-cli-pager
done
```

If API Gateway access logs are enabled, set a similar retention policy for that log group.

![Log retention](/images/5-Workshop/step6/s6-04.png)

#### 6.3 Infrastructure alarms

```bash
R=ap-southeast-1
TOPIC=arn:aws:sns:ap-southeast-1:<ACCOUNT_ID>:sentiment-alerts

# Lambda errors and throttles (4 functions x 2 = 8 alarms)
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

# API Gateway latency p95 > 2000 ms (matches /analyze under 2 seconds criterion)
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-api-latency \
  --namespace AWS/ApiGateway --metric-name Latency \
  --dimensions Name=ApiName,Value=sentiment-api Name=Stage,Value=prod \
  --extended-statistic p95 --period 300 --evaluation-periods 2 --datapoints-to-alarm 2 --threshold 2000 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager

# DLQ has messages
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-dlq-not-empty \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=sentiment-batch-dlq \
  --statistic Maximum --period 60 --evaluation-periods 1 --threshold 0 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager
```

Verify (you should see 11 alarms; starting in `INSUFFICIENT_DATA` and then transitioning to `OK` is normal):

```bash
aws cloudwatch describe-alarms --region $R --alarm-name-prefix sentiment- \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output table --no-cli-pager
```

Test sending an email by forcing the alarm state:

```bash
aws cloudwatch set-alarm-state --region $R --alarm-name sentiment-dlq-not-empty \
  --state-value ALARM --state-reason "Test gui email" --no-cli-pager
```

![Alarm list](/images/5-Workshop/step6/s6-05.png)
![Alarm email](/images/5-Workshop/step6/s6-06.png)

#### 6.4 Negative review ratio alarm (metric math)

If there is only 1 review in an hour and it is negative, the ratio is 100%, causing a false alarm. Therefore, only alert when there are **enough samples**: if the total number of reviews in the window is < 5, treat the ratio as 0.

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

# Optional: failed CSV rows
aws cloudwatch put-metric-alarm --region $R --alarm-name sentiment-batch-rows-failed \
  --namespace SentimentApp --metric-name BatchRowsFailed \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 10 \
  --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions $TOPIC --no-cli-pager
```

Meaning: in each 1-hour window, if there are at least 5 reviews and more than 40% are negative, send an email. The 40% threshold and minimum sample size of 5 are chosen for this lab; document the rationale in your report.

**Real test:** on the web UI, click **Analyze** about 6 times with a negative sentence (for example `Terrible product, waste of money`), and wait 5–10 minutes. This proves the entire chain from a real review to the email. (Forcing the state with `set-alarm-state` only verifies the email delivery path.)

![Negative ratio alarm](/images/5-Workshop/step6/s6-07.png)
![Submit negative review on web](/images/5-Workshop/step6/s6-11.png)

#### 6.5 Cost alerts (Budget → SNS)

Billing → Budgets → open the 10 USD budget from Step 0, verify the 50% / 80% thresholds and recipients. To send alerts via SNS, add the following statement to the **Access policy** of the `sentiment-alerts` topic:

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

then attach the topic ARN to the Budget alert.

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

Success prints `"DashboardValidationMessages": []`. Open CloudWatch → Dashboards → `sentiment-dashboard`, and choose a 3h or 1d time range. The first three dashboards per account are free.

**Sample observations when reading the dashboard:** `AnalyzeLatency` ~134 ms, API Gateway p95 peak ~916 ms, both under the 2-second target; the DLQ widget reflects messages from the invalid CSV test in Step 3 (action: inspect the messages and then **Purge** the DLQ). Record this in `docs/troubleshooting-log.md`.

![Overview dashboard](/images/5-Workshop/step6/s6-09.png)
![Dashboard after data arrives](/images/5-Workshop/step6/s6-10.png)

#### 6.7 Enable CloudTrail

```bash
aws cloudtrail describe-trails --region $R --no-cli-pager   # check if a trail already exists
```

If empty: CloudTrail → **Create trail**: name `sentiment-trail`, new S3 bucket `sentiment-cloudtrail-<ACCOUNT_ID>`, **Log file validation enabled**, CloudWatch Logs disabled, **Management events (Read + Write)** only (do not enable Data events/Insights as they incur charges). Management events on the first trail per region are free.

```bash
aws cloudtrail get-trail-status --region $R --name sentiment-trail --query '[IsLogging,LatestDeliveryTime]' --no-cli-pager
```

`IsLogging` must be `true`. Optional: add a lifecycle rule to delete logs in the CloudTrail bucket after 30 days. Take screenshots of the trail page (Logging) and **Event history** showing recent events (e.g., `PutMetricAlarm`, `PutDashboard`).

#### 6.8 Instant alerts: review with Negative score > 0.9

Flow: `DynamoDB Streams → Lambda sentiment-instant-alert → SNS → Email`. Applies only to reviews with `source = realtime` (submitted via `/analyze`); CSV reviews (`source = batch`) are already covered by the ratio alarm.

**6.8.1 Enable Stream on the table**

```bash
R=ap-southeast-1
aws dynamodb update-table --region $R --table-name sentiment-results \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_IMAGE \
  --no-cli-pager --query 'TableDescription.StreamSpecification'

aws dynamodb describe-table --region $R --table-name sentiment-results \
  --query 'Table.LatestStreamArn' --output text --no-cli-pager     # copy this ARN
```

**6.8.2 Lambda `sentiment-instant-alert`** (Python 3.12, timeout 10 seconds, environment variables `TOPIC_ARN`, `THRESHOLD=0.9`):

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

**6.8.3 Permissions:** attach `AWSLambdaDynamoDBExecutionRole` (to read the Stream) and inline policy `alert-sns-publish`:

```json
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": "sns:Publish",
    "Resource": "arn:aws:sns:ap-southeast-1:<ACCOUNT_ID>:sentiment-alerts" }] }
```

**6.8.4 Connect the Stream to Lambda with a `source = realtime` filter:**

```bash
aws lambda create-event-source-mapping --region $R --function-name sentiment-instant-alert \
  --event-source-arn <STREAM_ARN> --starting-position LATEST --batch-size 10 --maximum-retry-attempts 2 \
  --filter-criteria '{"Filters":[{"Pattern":"{\"eventName\":[\"INSERT\"],\"dynamodb\":{\"NewImage\":{\"source\":{\"S\":[\"realtime\"]}}}}"}]}' \
  --no-cli-pager --query '[UUID,State]'

aws lambda list-event-source-mappings --region $R --function-name sentiment-instant-alert \
  --query 'EventSourceMappings[].[State,StateTransitionReason]' --no-cli-pager   # must be Enabled
```

Test: on the web UI, enter `Terrible product, waste of money, I want a refund`; a few seconds later you should receive the email `Canh bao review tieu cuc`.

![Enable Stream](/images/5-Workshop/step6/s6-22.png)
![Stream ARN](/images/5-Workshop/step6/s6-23.png)
![Lambda instant-alert](/images/5-Workshop/step6/s6-24.png)
![Lambda permissions](/images/5-Workshop/step6/s6-25.png)
![Event source mapping](/images/5-Workshop/step6/s6-26.png)
![Instant alert email](/images/5-Workshop/step6/s6-27.png)
![Email details](/images/5-Workshop/step6/s6-28.png)

#### 6.9 Additional evidence from the web UI

The screenshots below were taken from the frontend while testing alerts and charts:

![Analyze a review](/images/5-Workshop/step6/s6-12.png)
![Analysis result](/images/5-Workshop/step6/s6-13.png)
![Negative reviews table](/images/5-Workshop/step6/s6-14.png)
![30-day trend chart](/images/5-Workshop/step6/s6-15.png)
![Chart by product](/images/5-Workshop/step6/s6-16.png)
![Web dashboard](/images/5-Workshop/step6/s6-17.png)

**1,000-review CSV processed in ~15 seconds** (meeting the under-1-minute criterion): upload `reviews1000.csv` and count the new items by `created_at`:

![Upload 1000 reviews](/images/5-Workshop/step6/s6-18.png)
![Processing progress](/images/5-Workshop/step6/s6-19.png)
![batch_done log](/images/5-Workshop/step6/s6-20.png)
![1000/1000 result](/images/5-Workshop/step6/s6-21.png)

> [!WARNING]
> Some CloudShell screenshots contain your Account ID in bucket names and Cognito user IDs. Redact this information before publishing.

#### Expected outcomes

- [x] EMF metrics `ReviewsAnalyzed`, `NegativeReviews`, `AnalyzeLatency` (+ `BatchRowsFailed`).
- [x] 11 infrastructure alarms + negative ratio alarm, all sending SNS emails; Budget cost alert.
- [x] `sentiment-dashboard` dashboard, 14-day log retention, CloudTrail Logging enabled.
- [x] Instant email when Negative score > 0.9.
