---
title: "Kiểm thử và đo lường"
date: 2026-12-12
weight: 9
chapter: false
pre: " <b> 5.8. </b> "
---


Chạy PowerShell trên máy cá nhân (đã có `$URL` và `$TOKEN` từ Bước 2; token hết hạn sau 1 giờ nên lấy mới trước khi chạy).

**Thứ tự khuyến nghị:** 8.1 → 8.2a → 8.2c (trả visibility timeout về 12 phút) → 8.4 → 8.3 (load test) → chờ sang giờ mới → 8.6.

#### 8.1 Chức năng: 4 loại cảm xúc

Chỗ chờ 400 ms giữ tốc độ dưới 5 request/giây để không dính 429.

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

Ghi vào báo cáo cột **mong đợi** và **thực tế**. Nếu Comprehend trả khác (NEUTRAL và MIXED hay lệch), ghi đúng kết quả thật và nhận xét, **không sửa câu cho khớp**. Hai câu NEGATIVE có điểm trên 0.9 nên sẽ gửi email từ `sentiment-instant-alert`.

![Kết quả 4 loại cảm xúc](/images/5-Workshop/step8/s8-01.png)

#### 8.2 Kịch bản lỗi

**a) Lỗi gọi API**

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

| Kịch bản | Mong đợi |
|----------|----------|
| Không token / token sai | 401 |
| JSON sai, text rỗng, thiếu text, 5001 byte | 400 |
| Đúng 5000 byte | 200 (kiểm tra biên) |

Nếu một ca trả 500 thay vì 400, đó là lỗi của hàm (chưa bắt ngoại lệ): ghi vào `troubleshooting-log.md` rồi sửa.

**b) Throttling:** dùng k6 chế độ spike ở mục 8.3 làm bằng chứng (ổn định hơn vòng lặp PowerShell tuần tự, thường không đủ nhanh để vượt Rate 5 / Burst 10).

**c) CSV sai định dạng vào DLQ:**

1. Purge DLQ trước (SQS → `sentiment-batch-dlq` → Purge) để thấy rõ 0 → 1.
2. Đổi visibility timeout của `sentiment-batch-queue` xuống **2 phút**, upload `missing-column.csv`, chờ 6–7 phút, poll DLQ thấy 1 message. Log có 3 dòng `batch_failed`; alarm `sentiment-dlq-not-empty` chuyển ALARM và email về.
3. **Trả visibility timeout về 12 phút.**

![8 ca lỗi API](/images/5-Workshop/step8/s8-02.png)
![Ca lỗi (tiếp)](/images/5-Workshop/step8/s8-03.png)
![Message trong DLQ](/images/5-Workshop/step8/s8-04.png)
![Alarm DLQ](/images/5-Workshop/step8/s8-05.png)

#### 8.3 Load test bằng k6

Cài k6: `winget install k6`. File `load.js`:

```javascript
import http from 'k6/http';
import { check } from 'k6';
import { Counter } from 'k6/metrics';

const URL = __ENV.URL, TOKEN = __ENV.TOKEN, MODE = __ENV.MODE || 'normal';
const throttled = new Counter('throttled_429');

export const options = MODE === 'normal' ? {
  // 4 req/s < giới hạn 5 req/s: đo latency thật, không bị 429
  scenarios: { normal: { executor: 'constant-arrival-rate', rate: 4, timeUnit: '1s',
    duration: '60s', preAllocatedVUs: 10, maxVUs: 20 } },
  thresholds: { http_req_duration: ['p(95)<2000'], http_req_failed: ['rate<0.01'] },
} : {
  // 20 req/s >> giới hạn: chứng minh throttling hoạt động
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
k6 run -e URL=$URL -e TOKEN=$TOKEN load.js                 # bình thường, ~240 request
k6 run -e URL=$URL -e TOKEN=$TOKEN -e MODE=spike load.js   # vượt giới hạn
```

| Chỉ số | Lần 1 (4 rps / 60 s) | Lần 2 (20 rps / 20 s) |
|--------|----------------------|------------------------|
| Số request | _điền_ | _điền_ |
| `http_req_duration` avg / p95 | _điền_ (đối chiếu p95 < 2 s) | _điền_ |
| Tỉ lệ lỗi | _điền_ | mong đợi chủ yếu 429, không 5xx |
| Số 429 (`throttled_429`) | 0 | _điền_ |

Chụp thêm widget Latency, 4XX/5XX và `AnalyzeLatency` trên dashboard. Theo báo cáo, `AnalyzeLatency` trung bình ~64–134 ms và p95 API Gateway đỉnh ~916 ms, đạt tiêu chí dưới 2 giây.

![Kết quả k6](/images/5-Workshop/step8/s8-06.png)

#### 8.4 Độ chính xác sơ bộ

Tạo `labeled.csv` khoảng 40 dòng (10 dòng mỗi nhãn, tiếng Anh, **gán nhãn trước khi xem kết quả Comprehend**, không dùng dấu phẩy trong câu):

```
product_id,text,label
P001,I love this product and it works great,POSITIVE
P001,Terrible quality and it broke after one day,NEGATIVE
P002,The package arrived on Tuesday,NEUTRAL
P002,The battery life is amazing but the screen scratches easily,MIXED
```

Upload lên CloudShell (Actions → Upload file) và chạy `python3 acc.py`:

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

Ghi vào báo cáo: accuracy tổng, ma trận nhầm lẫn và các câu sai. **Nêu rõ đây chỉ là đánh giá sơ bộ**: mẫu nhỏ (~40 câu), tự gán nhãn, một người gán, câu ngắn tiếng Anh. NEUTRAL và MIXED thường bị nhầm nhiều nhất.

![Kết quả độ chính xác](/images/5-Workshop/step8/s8-07.png)

#### 8.6 Kích hoạt alarm thật

Alarm `sentiment-negative-ratio-high` báo khi trong 1 giờ có ít nhất 5 review và hơn 40% là tiêu cực. Load test trước đó đã đẩy hàng trăm review trung tính vào cùng metric, nên hãy **chờ sang giờ mới** rồi mới bắn, nếu không tỉ lệ bị loãng.

1. **Ảnh "trước":**

```bash
aws cloudwatch describe-alarms --region ap-southeast-1 --alarm-names sentiment-negative-ratio-high \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output table --no-cli-pager
```

2. Tạo file 30 review tiêu cực:

```powershell
$neg = @("Terrible product and a waste of money","Worst purchase ever it broke immediately",
         "I hate it and it is completely useless","Awful service and the seller never replied",
         "Very disappointed it arrived damaged and dirty")
$lines = @("product_id,text")
1..30 | % { $lines += "P001,$($neg[$_ % 5]) number $_" }
$lines | Set-Content negative-burst.csv -Encoding UTF8
```

3. Upload dồn dập 3 đợt (tránh phút 50–59 của giờ để dữ liệu không bị chia hai cửa sổ), tổng 90 review tiêu cực:

```powershell
1..3 | % { Send-Csv .\negative-burst.csv; Start-Sleep -Seconds 5 }
```

`sentiment-instant-alert` chỉ lọc `source = realtime`, nên email nhận được ở đây chính là email của alarm.

4. Chờ 5–15 phút, kiểm tra:

```bash
aws cloudwatch describe-alarms --region ap-southeast-1 --alarm-names sentiment-negative-ratio-high \
  --query 'MetricAlarms[].[StateValue,StateReason]' --output text --no-cli-pager
```

5. **Thu bằng chứng:** alarm trước (OK), đồ thị `NegativeReviews`/`ReviewsAnalyzed` tăng vọt, alarm **In alarm** vượt ngưỡng 40, email ALARM nhận được (che email và Account ID), tab History hiện chuyển `OK → ALARM`.

![Alarm trước khi bắn](/images/5-Workshop/step8/s8-08.png)
![Metric tăng vọt](/images/5-Workshop/step8/s8-09.png)
![Alarm In alarm](/images/5-Workshop/step8/s8-10.png)
![Email ALARM](/images/5-Workshop/step8/s8-11.png)

#### Kết quả cần có

- [x] Bảng 4 loại cảm xúc (mong đợi vs thực tế).
- [x] Bảng kịch bản lỗi: 401/400/200 đúng như mong đợi; DLQ nhận CSV sai định dạng.
- [x] Số liệu k6 (latency, lỗi, 429) và đối chiếu tiêu chí p95 < 2 giây.
- [x] Accuracy sơ bộ kèm ma trận nhầm lẫn và ghi chú giới hạn.
- [x] Alarm chuyển ALARM thật kèm ảnh email.
