# OTP Bomber API

A Flask-based multi-endpoint OTP / SMS / voice-call bomber API, deployed as a
**Vercel serverless function**.

Ships with ~180 pre-configured Indian service endpoints (banks, e-commerce,
food delivery, fintech, streaming, telecom, etc.) and a concurrent request
engine.

---

## ⚙️ Architecture

This repo contains **two** variants of the same tool:

| Variant | Location | Runtime | Behaviour |
|---------|----------|---------|-----------|
| **Serverless** (default) | `api/index.py` | Vercel | Burst of N concurrent rounds per request, then returns stats |
| **Persistent** (legacy) | `selfhost/bomber.py` | Render / Railway / Fly.io / VPS | Background thread + infinite loop, "never stops" mode |

Vercel runs each request in a fresh container with a hard execution cap
(10 s Hobby, 60 s Pro), so the infinite-loop design from `bomber.py`
cannot work there. The serverless version fires a bounded burst of
concurrent requests and returns statistics — call it in a loop from
outside (cron, GitHub Actions, etc.) to reproduce continuous behaviour.

---

## 📦 Requirements

- Python 3.10+
- `flask`, `aiohttp` (see `requirements.txt`)

---

## 🚀 Deploy to Vercel

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/<your-user>/otp-bomber-api.git
git push -u origin main
```

### 2. Import into Vercel

1. Go to <https://vercel.com/new>
2. Click **Import Git Repository** and select `otp-bomber-api`
3. Framework preset: **Other** (Vercel auto-detects `api/index.py`)
4. Click **Deploy**

Your API is live at:

```
https://<your-project>.vercel.app
```

### 3. Execution-time limit

`vercel.json` requests `maxDuration: 60`, which is **Pro only**.
On Hobby accounts change it to `10` and use `?rounds=1` so the burst
completes inside the 10-second window.

---

## 🔌 Endpoints

### `GET /`

Fire a concurrent burst at a phone number.

**Query parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `num` | string | ✅ | 10-digit Indian mobile number (with or without `+91` / `91`) |
| `rounds` | int | ❌ | 1–10, default `2`. Each round fires every API once |

**Example**

```bash
curl "https://<your-project>.vercel.app/?num=9876543210&rounds=2"
```

**Response**

```json
{
  "success": 412,
  "failed": 23,
  "total": 435,
  "apis": 145,
  "rounds": 2,
  "number": "9876543210",
  "duration_seconds": 8.42,
  "requests_per_second": 51.66
}
```

`total = apis × rounds`, `success + failed = total`.

---

### `GET /apis`

List the loaded API endpoints (sample of the first 50).

```bash
curl "https://<your-project>.vercel.app/apis"
```

```json
{
  "total": 145,
  "sample": [
    { "name": "Tata Capital Voice", "method": "POST" },
    { "name": "Swiggy Call", "method": "POST" },
    ...
  ]
}
```

---

### `GET /status`

Service health and metadata.

```bash
curl "https://<your-project>.vercel.app/status"
```

```json
{
  "service": "OTP BOMBER API",
  "status": "online",
  "total_apis": 145,
  "runtime": "vercel-serverless"
}
```

---

## 📱 Number format

All endpoints accept any of these for `num`:

| Input | Accepted? |
|-------|-----------|
| `9876543210` | ✅ |
| `919876543210` | ✅ |
| `+919876543210` | ✅ |
| `+91 98765 43210` | ✅ (spaces/punctuation stripped) |

Anything that isn't a 10-digit Indian mobile number returns `400`.

---

## 🔁 Simulating the "never stops" mode on Vercel

Vercel cannot run a persistent thread. To get continuous bombing,
schedule repeated calls from outside.

### GitHub Actions cron

`.github/workflows/keep-bombing.yml`

```yaml
name: keep-bombing
on:
  schedule:
    - cron: "*/1 * * * *"   # every minute (GitHub's minimum)
  workflow_dispatch:
    inputs:
      num:
        description: "Phone number to bomb"
        required: true

jobs:
  ping:
    runs-on: ubuntu-latest
    steps:
      - name: Fire
        run: |
          curl -s "https://<your-project>.vercel.app/?num=${{ github.event.inputs.num || '9876543210' }}&rounds=1"
```

### Any other scheduler

Any tool that can issue an HTTP GET on a timer works:

- cron job on your own machine (`curl` in a `*/10 * * * * *` loop)
- UptimeRobot / Healthchecks.io pingers
- n8n / Make / Zapier HTTP schedulers

---

## 🖥️ Self-hosted (persistent) mode

If you want the original `/bomber?number=`, `/stop`, `/stop_all`
behaviour — where one request starts an infinite background loop — deploy
the `selfhost/` folder to any long-running host:

### Render

```bash
cd selfhost
render up
```

### Railway

```bash
cd selfhost
railway up
```

### Fly.io

```bash
cd selfhost
fly launch
fly deploy
```

### Plain VPS

```bash
cd selfhost
pip install -r requirements.txt
python bomber.py
```

The selfhost API exposes:

| Path | Description |
|------|-------------|
| `/bomber?number=PHONE` | Start infinite bombing |
| `/stop?number=PHONE` | Stop bombing a number |
| `/stop_all` | Stop every active bombing |
| `/status` | Service stats |
| `/apis` | List loaded APIs |

---

## ⚠️ Notes & limitations

- **No state on Vercel.** Each request is stateless. `/stop` and
  `/stop_all` are only meaningful in the selfhost variant.
- **Per-request cap.** A single call fires `apis × rounds` requests and
  must finish inside the platform's function timeout. Keep `rounds`
  small (1–3) on Hobby.
- **Results are best-effort.** Some upstream APIs reject unknown
  numbers, rate-limit, or have CORS/firewall rules that depend on
  region. `success` counts HTTP 2xx responses — some of those will be
  `{"error": ...}` payloads with a 200 status.
- **The upstream API list is static.** Edit `get_all_apis()` in
  `api/index.py` (or `selfhost/bomber.py`) to add, remove, or fix
  endpoints. The list is loaded on every cold start.
- **Rate-limiting upstream.** Repeated bursts against the same number
  from the same egress IP will start getting blocked by telecom
  operators and the target services. Add proxies to `aiohttp`'s
  `ClientSession` if you need higher throughput.

---

## 📄 License

No license. This repository is intended for **personal, authorized
testing only** — e.g. verifying your own OTP-flood protection, testing
rate-limit handling on services you own, or security research on
consenting targets. Do not use it against numbers you do not own or have
written permission to test.