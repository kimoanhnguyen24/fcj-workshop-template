---
title: "Frontend"
date: 2026-12-12
weight: 6
chapter: false
pre: " <b> 5.5. </b> "
---


Static web app (plain HTML/JS) including: **login**, **review submission form**, **CSV upload**, **negative reviews table**, **charts by product and trend** (Chart.js). Hosted on a **private S3 bucket**, served via **CloudFront with OAC**, then CORS is updated from `*` to the CloudFront domain.

#### 5.1 Private S3 + CloudFront (OAC)

**5.1a. Web hosting bucket:** S3 → Create bucket, General purpose, name `sentiment-frontend-<4 random digits>`, **Block all public access enabled**, default SSE-S3.

**5.1b. Test file:** in CloudShell:

```bash
echo '<h1>Frontend OK</h1>' > index.html
aws s3 cp index.html s3://<TEN_BUCKET>/index.html --content-type text/html
```

**5.1c. CloudFront distribution:** CloudFront → **Create distribution** (Free or Pay as you go plan), name `sentiment-frontend`, Origin type **Amazon S3** selecting the bucket just created, select **Allow private S3 bucket access to CloudFront (recommended)** (creates Origin Access Control), **do not enable WAF**.

**5.1d. Bucket policy and Default root object:** follow the **Copy policy / Update bucket policy** button so CloudFront can read the bucket (or paste the policy into S3 → Permissions → Bucket policy). Distribution → General → Settings → Edit → **Default root object = `index.html`**. Wait for status **Deployed**.

**5.1e. Verification:** opening `https://<CLOUDFRONT_DOMAIN>` must display `Frontend OK`; opening the S3 bucket URL directly must return `AccessDenied` (proof that the bucket is private).

![Create web bucket](/images/5-Workshop/step5/s5-01.png)
![CloudFront origin using OAC](/images/5-Workshop/step5/s5-02.png)
![Bucket policy for CloudFront](/images/5-Workshop/step5/s5-03.png)
![Access via CloudFront and direct S3 blocked](/images/5-Workshop/step5/s5-04.png)

#### 5.2 Confirm the 2 existing API contracts

| API | Request | Response |
|-----|---------|----------|
| `POST /analyze` | JSON `{ "product_id": "...", "text": "..." }`, header `Authorization: <IdToken>` | `{ id, product_id, sentiment, scores }` |
| `GET /upload-url` | header `Authorization` | `{ upload_url, key, method, content_type, expires_in }` |

Verify using `curl -X OPTIONS "$API/analyze"` (must include CORS headers) and `curl -H "Authorization: $TOKEN" "$API/upload-url"`.

![Test OPTIONS](/images/5-Workshop/step5/s5-05.png)
![Test /upload-url](/images/5-Workshop/step5/s5-06.png)

#### 5.3 Write the frontend

Create `index.html`, filling in the constants `API` and `CLIENT_ID` at the top of the script section. Login calls Cognito `InitiateAuth` directly (using the `USER_PASSWORD_AUTH` flow enabled in Step 2); `IdToken` is stored in `sessionStorage`.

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
<h1>Customer Review Sentiment Analysis</h1>

<section id="login">
  <h3>Sign In</h3>
  <input id="email" placeholder="Email"> <input id="pw" type="password" placeholder="Password">
  <button onclick="login()">Sign In</button> <span id="loginMsg" class="msg"></span>
</section>

<div id="app" class="hidden">
  <button onclick="logout()">Sign Out</button>

  <section>
    <h3>Enter Review</h3>
    <input id="pid" placeholder="product_id (e.g. P001)">
    <input id="text" placeholder="Review text (English)" size="50">
    <button onclick="analyze()">Analyze</button> <div id="analyzeMsg" class="msg"></div>
  </section>

  <section>
    <h3>Upload CSV (columns: product_id,text)</h3>
    <input id="file" type="file" accept=".csv"> <button onclick="uploadCsv()">Upload</button>
    <div id="uploadMsg" class="msg"></div>
  </section>

  <section>
    <h3>Latest Negative Reviews <button onclick="loadAll()">Refresh</button></h3>
    <table><thead><tr><th>Time</th><th>Product</th><th>Negative Score</th><th>Content</th></tr></thead>
    <tbody id="neg"></tbody></table>
  </section>

  <section><h3>Sentiment by Product</h3><canvas id="chProduct" height="110"></canvas></section>
  <section><h3>Daily Trend (30 days)</h3><canvas id="chTrend" height="110"></canvas></section>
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
  $("loginMsg").textContent = "Signing in...";
  const r = await fetch(`https://cognito-idp.${REGION}.amazonaws.com/`, {
    method: "POST",
    headers: { "Content-Type": "application/x-amz-json-1.1", "X-Amz-Target": "AWSCognitoIdentityProviderService.InitiateAuth" },
    body: JSON.stringify({ AuthFlow: "USER_PASSWORD_AUTH", ClientId: CLIENT_ID,
      AuthParameters: { USERNAME: $("email").value, PASSWORD: $("pw").value } })
  });
  const d = await r.json();
  if (!d.AuthenticationResult) { $("loginMsg").textContent = d.message || "Login failed"; return; }
  sessionStorage.setItem("idToken", d.AuthenticationResult.IdToken);
  $("pw").value = ""; $("loginMsg").textContent = ""; show();
}

async function api(path, opts = {}) {
  const r = await fetch(API + path, { ...opts, headers: { ...(opts.headers || {}), Authorization: token() } });
  if (r.status === 401) { logout(); throw new Error("Session expired"); }
  return r;
}

async function analyze() {
  $("analyzeMsg").textContent = "Analyzing...";
  const r = await api("/analyze", { method: "POST", headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ product_id: $("pid").value.trim(), text: $("text").value.trim() }) });
  const d = await r.json();
  $("analyzeMsg").textContent = r.ok ? `Result: ${d.sentiment} (negative=${d.scores.negative.toFixed(3)})` : `Error: ${d.error || r.status}`;
  if (r.ok) loadAll();
}

async function uploadCsv() {
  const f = $("file").files[0];
  if (!f) { $("uploadMsg").textContent = "Please select a CSV file first"; return; }
  const up = await (await api("/upload-url")).json();
  const put = await fetch(up.upload_url, { method: "PUT", headers: { "Content-Type": "text/csv" }, body: f });
  $("uploadMsg").textContent = put.ok ? "Uploaded. The system will process it in a few seconds, then click Refresh." : `Upload error: ${put.status}`;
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

Upload to the web bucket and invalidate the CloudFront cache if needed:

```bash
aws s3 cp index.html s3://<TEN_BUCKET>/index.html --content-type text/html
aws cloudfront create-invalidation --distribution-id <DIST_ID> --paths "/index.html"
```

> [!NOTE]
> Review content is escaped with `esc()` before being inserted into the table to prevent XSS. For long-term production use, switch to Authorization Code + PKCE (Hosted UI) instead of `USER_PASSWORD_AUTH`.

![Login screen](/images/5-Workshop/step5/s5-07.png)
![Review submission form](/images/5-Workshop/step5/s5-08.png)
![Negative reviews table](/images/5-Workshop/step5/s5-09.png)
![Chart.js charts](/images/5-Workshop/step5/s5-10.png)

#### 5.4 Change CORS from `*` to the CloudFront domain

Replace `*` with `https://<CLOUDFRONT_DOMAIN>` (without a trailing `/`) in **4 places**:

1. **Lambda** (`sentiment-analyze-fn`, `sentiment-upload-url-fn`, `sentiment-reader`): environment variable `ALLOWED_ORIGIN`.
2. **API Gateway**: for each resource, update the `OPTIONS` method response (header `Access-Control-Allow-Origin`) and then **Deploy API**. Add CORS to Gateway Responses 4XX/5XX (so 401/429 errors can still be read in the browser).
3. **S3 bucket `sentiment-uploads-...`**: CORS `AllowedOrigins` = CloudFront domain.
4. **Cognito app client**: Callback/Return URL = CloudFront domain.

Verify in the browser (F12 → Network): no CORS errors, login → analyze → upload CSV → charts all work. Try opening from another origin (e.g. `http://localhost:3000`); it must be blocked.

![Update CORS](/images/5-Workshop/step5/s5-11.png)
![Verify in browser](/images/5-Workshop/step5/s5-12.png)

#### Expected outcomes

- [x] Web app runs through CloudFront with a private bucket (direct S3 access is denied).
- [x] Full functionality: login, review submission, CSV upload, negative reviews table, 2 charts.
- [x] CORS allows only the CloudFront domain.
