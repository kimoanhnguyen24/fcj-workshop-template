---
title: "Frontend"
date: 2026-12-12
weight: 6
chapter: false
pre: " <b> 5.5. </b> "
---


Web tĩnh (HTML/JS thuần) gồm: **đăng nhập**, **form nhập review**, **upload CSV**, **bảng review tiêu cực**, **biểu đồ theo sản phẩm và xu hướng** (Chart.js). Lưu trên **S3 private**, phục vụ qua **CloudFront với OAC**, sau đó đổi CORS từ `*` sang domain CloudFront.

#### 5.1 S3 private + CloudFront (OAC)

**5.1a. Bucket chứa web:** S3 → Create bucket, General purpose, tên `sentiment-frontend-<4 số ngẫu nhiên>`, **Block all public access bật**, SSE-S3 mặc định.

**5.1b. File thử:** trong CloudShell:

```bash
echo '<h1>Frontend OK</h1>' > index.html
aws s3 cp index.html s3://<TEN_BUCKET>/index.html --content-type text/html
```

**5.1c. CloudFront distribution:** CloudFront → **Create distribution** (gói Free hoặc Pay as you go), tên `sentiment-frontend`, Origin type **Amazon S3** chọn bucket vừa tạo, chọn **Allow private S3 bucket access to CloudFront (recommended)** (tạo Origin Access Control), **không bật WAF**.

**5.1d. Bucket policy và Default root object:** làm theo nút **Copy policy / Update bucket policy** để CloudFront đọc được bucket (hoặc dán policy vào S3 → Permissions → Bucket policy). Distribution → General → Settings → Edit → **Default root object = `index.html`**. Chờ trạng thái **Deployed**.

**5.1e. Kiểm tra:** mở `https://<CLOUDFRONT_DOMAIN>` phải thấy `Frontend OK`; mở trực tiếp URL của bucket S3 phải bị `AccessDenied` (bằng chứng bucket private).

![Tạo bucket web](/images/5-Workshop/step5/s5-01.png)
![CloudFront origin dùng OAC](/images/5-Workshop/step5/s5-02.png)
![Bucket policy cho CloudFront](/images/5-Workshop/step5/s5-03.png)
![Truy cập qua CloudFront và S3 trực tiếp bị chặn](/images/5-Workshop/step5/s5-04.png)

#### 5.2 Xác định hợp đồng 2 API cũ

| API | Request | Response |
|-----|---------|----------|
| `POST /analyze` | JSON `{ "product_id": "...", "text": "..." }`, header `Authorization: <IdToken>` | `{ id, product_id, sentiment, scores }` |
| `GET /upload-url` | header `Authorization` | `{ upload_url, key, method, content_type, expires_in }` |

Kiểm tra bằng `curl -X OPTIONS "$API/analyze"` (phải có header CORS) và `curl -H "Authorization: $TOKEN" "$API/upload-url"`.

![Kiểm tra OPTIONS](/images/5-Workshop/step5/s5-05.png)
![Kiểm tra /upload-url](/images/5-Workshop/step5/s5-06.png)

#### 5.3 Viết frontend

Tạo file `index.html`, điền 3 hằng số `API`, `CLIENT_ID` ở đầu phần script. Đăng nhập gọi trực tiếp Cognito `InitiateAuth` (luồng `USER_PASSWORD_AUTH` đã bật ở Bước 2); `IdToken` lưu ở `sessionStorage`.

```html
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8">
  <title>Sentiment Dashboard</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>
  <style>
    body{font-family:system-ui,sans-serif;max-width:960px;margin:24px auto;padding:0 12px}
    section{border:1px solid #ddd;border-radius:8px;padding:12px;margin:12px 0}
    table{border-collapse:collapse;width:100%} td,th{border-bottom:1px solid #eee;padding:4px 8px;text-align:left}
    .hidden{display:none} .msg{color:#555}
  </style>
</head>
<body>
<h1>Phân tích review khách hàng</h1>

<section id="login">
  <h3>Đăng nhập</h3>
  <input id="email" placeholder="Email"> <input id="pw" type="password" placeholder="Mật khẩu">
  <button onclick="login()">Đăng nhập</button> <span id="loginMsg" class="msg"></span>
</section>

<div id="app" class="hidden">
  <button onclick="logout()">Đăng xuất</button>

  <section>
    <h3>Nhập review</h3>
    <input id="pid" placeholder="product_id (vd P001)">
    <input id="text" placeholder="Nội dung review (tiếng Anh)" size="50">
    <button onclick="analyze()">Phân tích</button> <div id="analyzeMsg" class="msg"></div>
  </section>

  <section>
    <h3>Upload CSV (cột: product_id,text)</h3>
    <input id="file" type="file" accept=".csv"> <button onclick="uploadCsv()">Upload</button>
    <div id="uploadMsg" class="msg"></div>
  </section>

  <section>
    <h3>Review tiêu cực mới nhất <button onclick="loadAll()">Làm mới</button></h3>
    <table><thead><tr><th>Thời gian</th><th>Sản phẩm</th><th>Điểm âm</th><th>Nội dung</th></tr></thead>
    <tbody id="neg"></tbody></table>
  </section>

  <section><h3>Cảm xúc theo sản phẩm</h3><canvas id="chProduct" height="110"></canvas></section>
  <section><h3>Xu hướng theo ngày (30 ngày)</h3><canvas id="chTrend" height="110"></canvas></section>
</div>

<script>
const API = "https://<API_ID>.execute-api.ap-southeast-1.amazonaws.com/prod";
const CLIENT_ID = "<CLIENT_ID>";
const REGION = "ap-southeast-1";
const $ = id => document.getElementById(id);
let charts = {};

const token = () => sessionStorage.getItem("idToken");
function show() { const ok = !!token(); $("login").classList.toggle("hidden", ok); $("app").classList.toggle("hidden", !ok); if (ok) loadAll(); }
function logout() { sessionStorage.removeItem("idToken"); show(); }

async function login() {
  $("loginMsg").textContent = "Đang đăng nhập...";
  const r = await fetch(`https://cognito-idp.${REGION}.amazonaws.com/`, {
    method: "POST",
    headers: { "Content-Type": "application/x-amz-json-1.1", "X-Amz-Target": "AWSCognitoIdentityProviderService.InitiateAuth" },
    body: JSON.stringify({ AuthFlow: "USER_PASSWORD_AUTH", ClientId: CLIENT_ID,
      AuthParameters: { USERNAME: $("email").value, PASSWORD: $("pw").value } })
  });
  const d = await r.json();
  if (!d.AuthenticationResult) { $("loginMsg").textContent = d.message || "Đăng nhập thất bại"; return; }
  sessionStorage.setItem("idToken", d.AuthenticationResult.IdToken);
  $("pw").value = ""; $("loginMsg").textContent = ""; show();
}

async function api(path, opts = {}) {
  const r = await fetch(API + path, { ...opts, headers: { ...(opts.headers || {}), Authorization: token() } });
  if (r.status === 401) { logout(); throw new Error("Phiên đăng nhập hết hạn"); }
  return r;
}

async function analyze() {
  $("analyzeMsg").textContent = "Đang phân tích...";
  const r = await api("/analyze", { method: "POST", headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ product_id: $("pid").value.trim(), text: $("text").value.trim() }) });
  const d = await r.json();
  $("analyzeMsg").textContent = r.ok ? `Kết quả: ${d.sentiment} (negative=${d.scores.negative.toFixed(3)})` : `Lỗi: ${d.error || r.status}`;
  if (r.ok) loadAll();
}

async function uploadCsv() {
  const f = $("file").files[0];
  if (!f) { $("uploadMsg").textContent = "Chọn file CSV trước"; return; }
  const up = await (await api("/upload-url")).json();
  const put = await fetch(up.upload_url, { method: "PUT", headers: { "Content-Type": "text/csv" }, body: f });
  $("uploadMsg").textContent = put.ok ? "Đã upload, hệ thống sẽ xử lý trong vài giây rồi bấm Làm mới." : `Upload lỗi: ${put.status}`;
}

const esc = s => String(s).replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));

async function loadNegative() {
  const d = await (await api("/reviews?sentiment=NEGATIVE&limit=20")).json();
  $("neg").innerHTML = (d.items || []).map(i =>
    `<tr><td>${esc(i.created_at)}</td><td>${esc(i.product_id)}</td><td>${(i.scores?.negative ?? 0).toFixed(3)}</td><td>${esc(i.text)}</td></tr>`).join("");
}

function draw(id, cfg) { charts[id]?.destroy(); charts[id] = new Chart($(id), cfg); }
const COLORS = { POSITIVE: "#2e7d32", NEGATIVE: "#c62828", NEUTRAL: "#9e9e9e", MIXED: "#f9a825" };

async function loadProducts() {
  const d = await (await api("/stats/products")).json();
  draw("chProduct", { type: "bar",
    data: { labels: d.products.map(p => p.product_id),
      datasets: Object.keys(COLORS).map(s => ({ label: s, backgroundColor: COLORS[s], data: d.products.map(p => p.counts[s]) })) },
    options: { scales: { x: { stacked: true }, y: { stacked: true, beginAtZero: true } } } });
}

async function loadTrend() {
  const d = await (await api("/stats/trend?days=30")).json();
  draw("chTrend", { type: "line",
    data: { labels: d.series.map(x => x.date),
      datasets: Object.keys(COLORS).map(s => ({ label: s, borderColor: COLORS[s], data: d.series.map(x => x.counts[s]), tension: .2 })) },
    options: { scales: { y: { beginAtZero: true } } } });
}

const loadAll = () => Promise.all([loadNegative(), loadProducts(), loadTrend()]).catch(e => console.error(e));
show();
</script>
</body>
</html>
```

Upload lên bucket web và làm mới cache CloudFront nếu cần:

```bash
aws s3 cp index.html s3://<TEN_BUCKET>/index.html --content-type text/html
aws cloudfront create-invalidation --distribution-id <DIST_ID> --paths "/index.html"
```

> [!NOTE]
> Nội dung review được `esc()` trước khi chèn vào bảng để tránh XSS. Với bản dùng lâu dài nên chuyển sang Authorization Code + PKCE (Hosted UI) thay vì `USER_PASSWORD_AUTH`.

![Màn hình đăng nhập](/images/5-Workshop/step5/s5-07.png)
![Form nhập review](/images/5-Workshop/step5/s5-08.png)
![Bảng review tiêu cực](/images/5-Workshop/step5/s5-09.png)
![Biểu đồ Chart.js](/images/5-Workshop/step5/s5-10.png)

#### 5.4 Đổi CORS từ `*` sang domain CloudFront

Thay `*` bằng `https://<CLOUDFRONT_DOMAIN>` (không có dấu `/` cuối) ở **4 nơi**:

1. **Lambda** (`sentiment-analyze-fn`, `sentiment-upload-url-fn`, `sentiment-reader`): biến môi trường `ALLOWED_ORIGIN`.
2. **API Gateway**: với mỗi resource, sửa response của method `OPTIONS` (header `Access-Control-Allow-Origin`) rồi **Deploy API**. Bổ sung CORS cho Gateway Responses 4XX/5XX (để lỗi 401/429 vẫn đọc được trên trình duyệt).
3. **S3 bucket `sentiment-uploads-...`**: CORS `AllowedOrigins` = domain CloudFront.
4. **Cognito app client**: Callback/Return URL = domain CloudFront.

Kiểm tra trên trình duyệt (F12 → Network): không có lỗi CORS, đăng nhập → phân tích → upload CSV → biểu đồ đều hoạt động. Thử mở từ origin khác (ví dụ `http://localhost:3000`) phải bị chặn.

![Sửa CORS](/images/5-Workshop/step5/s5-11.png)
![Kiểm tra trên trình duyệt](/images/5-Workshop/step5/s5-12.png)

#### Kết quả cần có

- [x] Web chạy qua CloudFront, bucket private (truy cập S3 trực tiếp bị từ chối).
- [x] Đủ chức năng: đăng nhập, nhập review, upload CSV, bảng tiêu cực, 2 biểu đồ.
- [x] CORS chỉ cho phép domain CloudFront.
