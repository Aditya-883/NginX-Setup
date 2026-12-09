# Nginx Edge Reverse Proxy (`nginx-edge`)

A production-ready **Nginx reverse proxy** running in Docker that serves **`https://app.react.local.com`** in front of **React App 1** (and is structured to support future React Apps 2, 3, and 4).

```text
User Browser (https://app.react.local.com)
       │
       ▼
  nginx-edge (Docker · nginx:1.27-alpine)
  ├── Forces HTTP (:80) → HTTPS (:443, TLS 1.2/1.3, HTTP/2)
  ├── Applies edge security headers & rate limiting (429)
  ├── Load-balances traffic (least_conn + passive failover)
  └── Forwards WebSockets for Vite Hot Module Replacement (HMR)
       │
       ▼
  React App 1 (localhost:5173 in local dev · Docker replicas in prod)
```

---

## Quick Start for Frontend Developers (~3 Minutes, One-Time Setup)

> **You do not need to edit any Nginx config files.** Keep `nginx-edge` as a **separate folder next to your React repo** (never inside it):
> ```text
> your-workspace/
> ├── react-app-1/     # Your React + Vite repo
> └── nginx-edge/      # This repo
> ```

### Prerequisites
- **Docker Desktop** installed and running *(on Windows + WSL2, enable **Settings → Resources → WSL Integration → Ubuntu**)*
- **`mkcert`** installed (creates a locally trusted HTTPS certificate so Chrome/Edge shows no SSL warning)

### Step 1: Clone This Repo Next to Your React Project
```bash
git clone <YOUR_NGINX_EDGE_REPO_URL> nginx-edge
cd nginx-edge
```

### Step 2: Map `app.react.local.com` in Your `hosts` File
- **Windows (PowerShell — Run as Administrator):**
  ```powershell
  Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "`n127.0.0.1 app.react.local.com"
  ```
- **macOS / Linux:**
  ```bash
  echo "127.0.0.1 app.react.local.com" | sudo tee -a /etc/hosts
  ```

### Step 3: Generate Local Trusted HTTPS Certificates
- **Windows (PowerShell — Run as Administrator):**
  ```powershell
  winget install FiloSottile.mkcert
  # Close & reopen PowerShell as Admin, then run:
  mkcert -install
  mkdir -Force C:\temp-certs
  mkcert -cert-file C:\temp-certs\app.react.local.com.pem `
         -key-file C:\temp-certs\app.react.local.com-key.pem `
         app.react.local.com
  ```
  Then move the two `.pem` files into this repo's `certs/` folder:
  - **WSL2 (Ubuntu terminal inside `nginx-edge`):**
    ```bash
    mkdir -p certs && cp /mnt/c/temp-certs/*.pem ./certs/ && rm -rf /mnt/c/temp-certs
    ```
  - **Windows PowerShell (inside `nginx-edge`):**
    ```powershell
    mkdir -Force certs; Move-Item C:\temp-certs\*.pem .\certs\; Remove-Item C:\temp-certs
    ```

- **macOS / Linux (inside `nginx-edge`):**
  ```bash
  brew install mkcert
  mkcert -install
  mkdir -p certs
  mkcert -cert-file certs/app.react.local.com.pem \
         -key-file certs/app.react.local.com-key.pem \
         app.react.local.com
  ```
> **Important:** Fully close and reopen Chrome/Edge once after `mkcert -install` so your browser loads the trusted certificate.

### Step 4: Allow the Domain in Your React `vite.config.js` / `vite.config.ts`
Add these lines inside `server` in your **React repository**:
```js
export default defineConfig({
  server: {
    host: true,
    port: 5173,
    allowedHosts: ['app.react.local.com'],
  },
});
```
*(If your React app configures an OIDC/Keycloak login redirect URL, set it to `https://app.react.local.com` when testing behind Nginx.)*

### Step 5: Connect `.env` to Vite & Start Nginx
Inside this `nginx-edge` folder:
1. Create your local `.env` file:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and set it to point at your local Vite server (`5173`):
   ```env
   DOMAIN=app.react.local.com
   REACT_APP1_PRIMARY=host.docker.internal:5173
   REACT_APP1_SECONDARY_LINE=
   ```
3. Start Nginx:
   ```bash
   docker compose up -d nginx-edge
   ```

---

## Daily Workflow (2 Terminals)

1. **Terminal 1 (inside `react-app-1`):** Run `npm run dev` (starts Vite on `:5173`)
2. **Terminal 2 (inside `nginx-edge`):** Ensure Nginx is up with `docker compose up -d nginx-edge`
3. **Browser:** Open **`https://app.react.local.com`** *(do **not** open `http://localhost:5173` directly — Nginx automatically forwards traffic to your `5173` server)*

### How to Confirm It Worked
- Your browser shows a **valid HTTPS lock icon** on `https://app.react.local.com` with no SSL warning.
- Editing and saving a React component triggers **Hot Reload (HMR)** automatically.
- Refreshing a nested React Router page (e.g., `/dashboard/settings`) loads cleanly without a `404`.
- To stop Nginx when done: `docker compose down`.

---

## How the Nginx Setup Works (File-by-File)

```text
nginx-edge/
├── docker-compose.yml               # Runs nginx-edge + 2 dummy SPA containers for standalone testing
├── .env.example                     # Safe env template (committed; .env & certs/ are gitignored)
├── nginx.conf                       # Global worker tuning, gzip, JSON logs & rate-limit zones
├── snippets/
│   ├── ssl-params.conf              # TLS 1.2/1.3 & SSL session caching
│   ├── security-headers.conf        # HSTS, CSP, X-Frame-Options, nosniff, Referrer-Policy
│   └── proxy-params.conf            # X-Forwarded-* headers, timeouts & WebSocket (HMR) upgrade
├── templates/
│   └── app-react-1.conf.template    # Auto-rendered via envsubst on container start
├── dummy-app/                       # Temporary 2-replica SPA used to verify LB & SPA fallback
└── certs/                           # Local mkcert .pem files (never committed)
```

### What Each Nginx Feature Does
- **Zero Hardcoded Domains (`templates/app-react-1.conf.template`):** On startup, `nginx:1.27-alpine` runs `envsubst` to inject `${DOMAIN}` and upstream addresses from `.env` into `/etc/nginx/conf.d/app-react-1.conf`.
- **HTTPS & HTTP/2 (`snippets/ssl-params.conf`):** Port `80` permanently redirects (`301`) to Port `443` with TLS 1.2/1.3 enabled.
- **Load Balancing & Passive Failover (`upstream react_app_1`):** Uses `least_conn` with `keepalive 32` and `max_fails=3 fail_timeout=30s` so traffic shifts automatically if a frontend replica fails.
- **Security Hardening (`nginx.conf` & `snippets/security-headers.conf`):** Hides the Nginx version (`server_tokens off`), expands header buffers (`4 32k`), sets `HSTS`/`CSP`/`nosniff`/`X-Frame-Options`, and rate-limits bursts (`20 req/s`, burst `40`, returning `429`).
- **Vite HMR / WebSockets (`snippets/proxy-params.conf`):** Forwards `Upgrade` and `Connection` headers for live reload.
- **Health Check & JSON Logs:** `/nginx-health` returns `200 OK`, and access logs emit structured JSON (`request_id`, `upstream_addr`, `upstream_response_time`, `status`).

---

## Common Issues & Quick Fixes

| Issue | Cause | Quick Fix |
| :--- | :--- | :--- |
| **`502 Bad Gateway`** | Vite isn't running or isn't bound to `host: true`. | Run `npm run dev` and confirm `host: true` is in `vite.config.js`. |
| **`Blocked request. This host is not allowed`** | Vite 6+ blocks custom domains by default. | Add `allowedHosts: ['app.react.local.com']` in `vite.config.js`. |
| **`NET::ERR_CERT_AUTHORITY_INVALID`** | Browser cached the old cert store before `mkcert -install`. | Fully close & reopen Chrome/Edge (Windows: `taskkill /F /IM msedge.exe`). |
| **`Refused to connect... Content-Security-Policy`** | An API origin your frontend calls isn't allowlisted in CSP yet. | Ask the Nginx maintainer to add it to `snippets/security-headers.conf`. |
| **`429 Too Many Requests`** | Rate limiter triggered (`20 req/s`, burst `40`). | Check for infinite `useEffect` fetch loops. |

---

## Standalone Testing & Maintenance (DevOps)
- **Test Without Vite:** Keep `.env` pointed at `dummy-react-1:80` and `dummy-react-2:80` and run `docker compose up -d` to verify HTTPS, SPA deep-link reloads (`/dashboard/settings`), load balancing, failover, and `429` rate limiting.
- **Useful Commands:**
  ```bash
  docker exec nginx-edge nginx -t                     # Validate Nginx syntax
  curl -sk https://app.react.local.com/nginx-health   # Health check (expect: OK)
  docker logs -f nginx-edge                           # Stream structured JSON logs
  ```
- **Adding Future React Apps (2, 3, 4):** Drop in a new `templates/app-react-N.conf.template` reusing `snippets/*`, add its upstream variables to `.env.example`, and recreate `nginx-edge`.
