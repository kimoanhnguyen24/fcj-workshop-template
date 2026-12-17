---
title: "Testing and Measurement"
date: 2026-12-12
weight: 9
chapter: false
pre: " <b> 5.8. </b> "
---


Run PowerShell on your local machine (with `$URL` and `$TOKEN` from Step 2; the token expires after 1 hour, so fetch a new one before running).

**Recommended order:** 8.1 → 8.2a → 8.2c (restore visibility timeout to 12 minutes) → 8.4 → 8.3 (load test) → wait for the next hour → 8.6.

#### 8.1 Functional: 4 sentiment types

The 400 ms wait keeps the rate below 5 requests/second to avoid hitting 429.

```powershell
$cases = @(
 @("POSITIVE","I love this product and it works great"),
 @("POSITIVE","Absolutely fantastic service and fast delivery"),
 @("NEGATIVE","Terrible quality and it broke after one day"),
 @("NEGATIVE","Worst purchase ever and a complete waste of money"),
 @("NEUTRAL","The package arrived on Tuesday"),
 @("NEUTRAL","The box contains one charger and one cable"),
 @("MIXED","The battery life is amazing but the screen scratches easily"),
 @("MIXED","Great design but the customer support was awful")
)
foreach ($c in $cases) {
  $b = @{ product_id="P001"; text=$c[1] } | ConvertTo-Json
  $r = Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" -Headers @{Authorization=$TOKEN} -Body $b
  "{0,-9} -> {1,-9} | {2}" -f $c[0], $r.sentiment, $c[1]
  Start-Sleep -Milliseconds 400
}
```

Record the **expected** and **actual** columns in your report. If Comprehend returns something different (NEUTRAL and MIXED often diverge), record the exact actual result and comment on it—**do not edit sentences to make them match**. The two NEGATIVE sentences have scores above 0.9, so they will trigger emails from `sentiment-instant-alert`.

![Results for 4 sentiment types](/images/5-Workshop/step8/s8-01.png)

#### 8.2 Error scenarios

**a) API call errors**

```powershell
function Call-Api($body, $token) {
  $h = @{}; if ($token) { $h.Authorization = $token }
  try {
    $r = Invoke-RestMethod -Method Post -Uri $URL -ContentType "application/json" -Headers $h -Body $body
    "200  " + ($r | ConvertTo-Json -Compress)
  } catch { "$($_.Exception.Response.StatusCode.value__)  $($_.ErrorDetails.Message)" }
}
$ok = '{"product_id":"P001","text":"I love it"}'
"--- Không token";           Call-Api $ok $null
"--- Token sai";             Call-Api $ok "abc.def.ghi"
"--- JSON sai";              Call-Api '{"product_id":"P001","text":' $TOKEN
"--- Text rỗng";             Call-Api '{"product_id":"P001","text":""}' $TOKEN
"--- Text toàn khoảng trắng"; Call-Api '{"product_id":"P001","text":"   "}' $TOKEN
"--- Thiếu field text";      Call-Api '{"product_id":"P001"}' $TOKEN
"--- Đúng 5000 byte";        Call-Api (@{product_id="P001"; text=("a"*5000)} | ConvertTo-Json) $TOKEN
"--- 5001 byte";             Call-Api (@{product_id="P001"; text=("a"*5001)} | ConvertTo-Json) $TOKEN
```

| Scenario | Expected |
|----------|----------|
| No token / invalid token | 401 |
| Invalid JSON, empty text, missing text, 5001 bytes | 400 |
| Exactly 5000 bytes | 200 (boundary check) |

If a case returns 500 instead of 400, that is a function bug (unhandled exception): log it in `troubleshooting-log.md` and fix it.

**b) Throttling:** use k6 in spike mode in section 8.3 as evidence (more reliable than a sequential PowerShell loop, which is usually not fast enough to exceed Rate 5 / Burst 10).

**c) Malformed CSV to DLQ:**

1. Purge the DLQ first (SQS → `sentiment-batch-dlq` → Purge) so the 0 → 1 transition is clear.
2. Lower the visibility timeout of `sentiment-batch-queue` to **2 minutes**, upload `missing-column.csv`, wait 6–7 minutes, and poll the DLQ to see 1 message. Logs show 3 `batch_failed` lines; the `sentiment-dlq-not-empty` alarm transitions to ALARM and sends an email.
3. **Restore the visibility timeout to 12 minutes.**

![8 API error cases](/images/5-Workshop/step8/s8-02.png)
![Error cases (cont.)](/images/5-Workshop/step8/s8-03.png)
![Message in DLQ](/images/5-Workshop/step8/s8-04.png)
![DLQ alarm](/images/5-Workshop/step8/s8-05.png)

#### 8.3 Load testing with k6

Install k6: `winget install k6`. File `load.js`:

```javascript
import http from 'k6/http';
import { check } from 'k6';
import { Counter } from 'k6/metrics';

const URL = __ENV.URL, TOKEN = __ENV.TOKEN, MODE = __ENV.MODE || 'normal';
const throttled = new Counter('throttled_429');

export const options = MODE === 'normal' ? {
  // 4 req/s < 5 req/s limit: measure actual latency without 429s
  scenarios: { normal: { executor: 'constant-arrival-rate', rate: 4, timeUnit: '1s',
    duration: '60s', preAllocatedVUs: 10, maxVUs: 20 } },
  thresholds: { http_req_duration: ['p(95)<2000'], http_req_failed: ['rate<0.01'] },
} : {
  // 20 req/s >> limit: prove throttling works
  scenarios: { spike: { executor: 'constant-arrival-rate', rate: 20, timeUnit: '1s',
    duration: '20s', preAllocatedVUs: 30, maxVUs: 50 } },
};
if (MODE !== 'normal') http.setResponseCallback(http.expectedStatuses(200, 429));

export default function () {
  const res = http.post(URL,
    JSON.stringify({ product_id: 'P001', text: 'The package arrived on Tuesday' }),
    { headers: { 'Content-Type': 'application/json', Authorization: TOKEN } });
  if (res.status === 429) throttled.add(1);
  check(res, { 'status ok': (r) => r.status === 200 || (MODE !== 'normal' && r.status === 429) });
}
```

```powershell
k6 run -e URL=$URL -e TOKEN=$TOKEN load.js                 # normal, ~240 requests
k6 run -e URL=$URL -e TOKEN=$TOKEN -e MODE=spike load.js   # exceeds limit
```

| Metric | Run 1 (4 rps / 60 s) | Run 2 (20 rps / 20 s) |
|--------|----------------------|------------------------|
| Request count | _fill in_ | _fill in_ |
| `http_req_duration` avg / p95 | _fill in_ (compare against p95 < 2 s) | _fill in_ |
| Error rate | _fill in_ | expected mostly 429, no 5xx |
| 429 count (`throttled_429`) | 0 | _fill in_ |

Also capture screenshots of the Latency, 4XX/5XX, and `AnalyzeLatency` widgets on the dashboard. According to the report, `AnalyzeLatency` averaged ~64–134 ms and API Gateway p95 peaked at ~916 ms, meeting the under-2-second criterion.

![k6 results](/images/5-Workshop/step8/s8-06.png)

#### 8.4 Preliminary accuracy

Create `labeled.csv` with about 40 rows (10 rows per label, in English, **labeled before viewing Comprehend results**, with no commas inside sentences):

```
product_id,text,label
P001,I love this product and it works great,POSITIVE
P001,Terrible quality and it broke after one day,NEGATIVE
P002,The package arrived on Tuesday,NEUTRAL
P002,The battery life is amazing but the screen scratches easily,MIXED
```

Upload to CloudShell (Actions → Upload file) and run `python3 acc.py`:

```python
import csv, boto3
from collections import Counter

LABELS = ["POSITIVE", "NEGATIVE", "NEUTRAL", "MIXED"]
comp = boto3.client("comprehend", region_name="ap-southeast-1")
rows = list(csv.DictReader(open("labeled.csv", encoding="utf-8-sig")))
pred = [None] * len(rows)
for i in range(0, len(rows), 25):
    chunk = rows[i:i + 25]
    res = comp.batch_detect_sentiment(TextList=[r["text"] for r in chunk], LanguageCode="en")
    for e in res["ErrorList"]:
        print("ERR", i + e["Index"], e["ErrorMessage"])
    for r in res["ResultList"]:
        pred[i + r["Index"]] = r["Sentiment"]

ok, cm = 0, Counter()
for row, p in zip(rows, pred):
    t = row["label"].strip().upper()
    cm[(t, p)] += 1
    ok += (t == p)
    if t != p:
        print("SAI:", t, "->", p, "|", row["text"])
print(f"\nAccuracy: {ok}/{len(rows)} = {ok/len(rows):.1%}")
print("true\\pred", *[f"{l[:4]:>5}" for l in LABELS])
for t in LABELS:
    print(f"{t:<9}", *[f"{cm[(t, p)]:>5}" for p in LABELS])
```

Include in the report: overall accuracy, confusion matrix, and misclassified sentences. **State clearly that this is only a preliminary evaluation**: small sample (~40 sentences), self-labeled, single annotator, short English sentences. NEUTRAL and MIXED are most commonly confused.

![Accuracy results](/images/5-Workshop/step8/s8-07.png)

#### 8.6 Trigger a real alarm

The `sentiment-negative-ratio-high` alarm triggers when within 1 hour there are at least 5 reviews and more than 40% are negative. The earlier load test pushed hundreds of neutral reviews into the same metric, so **wait until the next hour** before firing; otherwise the ratio will be diluted.

1. **"Before" screenshot:**

```bash
aws cloudwatch describe-alarms --region ap-southeast-1 --alarm-names sentiment-negative-ratio-high \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output table --no-cli-pager
```

2. Create a file with 30 negative reviews:

```powershell
$neg = @("Terrible product and a waste of money","Worst purchase ever it broke immediately",
         "I hate it and it is completely useless","Awful service and the seller never replied",
         "Very disappointed it arrived damaged and dirty")
$lines = @("product_id,text")
1..30 | % { $lines += "P001,$($neg[$_ % 5]) number $_" }
$lines | Set-Content negative-burst.csv -Encoding UTF8
```

3. Upload in 3 rapid batches (avoid minutes 50–59 of the hour so data is not split across two windows), totaling 90 negative reviews:

```powershell
1..3 | % { Send-Csv .\negative-burst.csv; Start-Sleep -Seconds 5 }
```

`sentiment-instant-alert` only filters `source = realtime`, so the email received here is the alarm email itself.

4. Wait 5–15 minutes, then check:

```bash
aws cloudwatch describe-alarms --region ap-southeast-1 --alarm-names sentiment-negative-ratio-high \
  --query 'MetricAlarms[].[StateValue,StateReason]' --output text --no-cli-pager
```

5. **Collect evidence:** alarm before (OK), `NegativeReviews`/`ReviewsAnalyzed` chart spiking, alarm **In alarm** exceeding the 40 threshold, ALARM email received (mask email and Account ID), History tab showing the `OK → ALARM` transition.

![Alarm before firing](/images/5-Workshop/step8/s8-08.png)
![Spiking metrics](/images/5-Workshop/step8/s8-09.png)
![Alarm In alarm](/images/5-Workshop/step8/s8-10.png)
![ALARM email](/images/5-Workshop/step8/s8-11.png)

#### Expected deliverables

- [x] Table of 4 sentiment types (expected vs. actual).
- [x] Error scenario table: 401/400/200 as expected; DLQ receives malformed CSV.
- [x] k6 metrics (latency, errors, 429s) compared against the p95 < 2 s criterion.
- [x] Preliminary accuracy with confusion matrix and limitation notes.
- [x] Real alarm transition to ALARM with email screenshot.
