# Nginx Edge Reverse Proxy (`nginx-edge`)

Dockerized **Nginx (`nginx:1.27-alpine`)** edge reverse proxy serving React frontend apps, Keycloak OIDC, and Liferay DXP under **one single local HTTPS domain (`https://app.react.local.com`)** with HTTP/2, security headers, load balancing, zero-downtime failover, and `.env`-configurable rate limiting.

> **Scope Boundary:** `nginx-edge` fronts **React (`/`)**, **Keycloak (`/keycloak/`)**, and **Liferay (`/liferay/`)** on `https://app.react.local.com`. All Spring Boot business APIs (`/api/**`) go through `api-gateway` (`http://localhost:8090`), never through Nginx.

---

## Architecture & Routing

| Public Endpoint | Upstream (`.env`) | Purpose |
| :--- | :--- | :--- |
| `http://app.react.local.com:80` | `301` → `https://$host$request_uri` | Automatic HTTPS redirect |
| `https://app.react.local.com/` | `REACT_APP1_PRIMARY` / `SECONDARY` | React App 1 (`least_conn` + passive failover + Vite HMR WebSockets) |
| `https://app.react.local.com/keycloak/` | `KEYCLOAK_UPSTREAM` (`192.168.1.12:8080`) | Same-origin Keycloak OIDC & JWKS proxy (`128k/256k` buffers) |
| `https://app.react.local.com/liferay/` | `LIFERAY_UPSTREAM` (`192.168.1.10:8080`) | Same-origin Liferay Portal & OAuth2 PKCE proxy (strips `/liferay/`, `100m` uploads, `300s` timeouts) |
| `https://app.react.local.com/nginx-health` | Nginx local | Edge health probe (`200 OK`) |

### Key Features
- **Single-Domain HTTPS (TLS 1.2/1.3 & HTTP/2):** One `hosts` entry and one `mkcert app.react.local.com` certificate cover React, Keycloak, and Liferay—making Liferay and Keycloak **same-origin** with React (no cross-origin CORS friction).
- **Scoped Security Headers & CSP:** `security-headers.conf` and React's strict `Content-Security-Policy` apply only to `location /` so they never block Liferay Portal/PKCE at `/liferay/` or Keycloak at `/keycloak/`.
- **`.env`-Configurable Rate Limits & CSP:** `REQ_RATE`, `REQ_BURST`, `CONN_LIMIT`, and `CSP_CONNECT_SRC` are injected via `envsubst` at container startup.
- **Modular & Zero-Secret:** Shared `snippets/` make it easy to add `app-react-2` through `app-react-4`; `.env` and `certs/*.pem` are gitignored.

---

## Folder Structure

```text
nginx-edge/
├── .env.example                          # Template with prod defaults & Vite dev notes (copy to .env)
├── .gitattributes                        # Enforces LF line endings across Windows & WSL2
├── .gitignore                            # Ignores .env and certs/*.pem
├── docker-compose.yml                    # nginx-edge (:80/:443) + dummy SPA test replicas
├── nginx.conf                            # Global worker, gzip, proxy hash, and JSON logging config
├── README.md
├── certs/                                # Local mkcert .pem files (never committed)
├── dummy-app/                            # Built-in 2-replica SPA pages for smoke testing
├── snippets/
│   ├── proxy-params.conf                 # Common proxy headers, HTTP/1.1, WebSocket upgrade, 300s timeouts
│   ├── security-headers.conf             # HSTS, X-Content-Type-Options, Referrer-Policy, X-Frame-Options
│   └── ssl-params.conf                   # TLS 1.2/1.3 ciphers and session settings
└── templates/
    └── app-react-1.conf.template         # envsubst template (rate zones, /keycloak/, /liferay/, /)
```

---

## Prerequisites

1. **Docker Desktop** installed and running.
2. **`mkcert`** installed locally:
   - **Windows (PowerShell as Admin):** `winget install FiloSottile.mkcert` (or `choco install mkcert`)
   - **macOS:** `brew install mkcert`
   - **Ubuntu/Debian:** `sudo apt install libnss3-tools` + install `mkcert`
3. **Administrator / `sudo` access** (one-time) to update your `hosts` file.

---

## Step-by-Step Setup

### Step 1: Map `app.react.local.com` in `hosts`

Use `127.0.0.1` when running `nginx-edge` locally (or replace with the Nginx host's LAN IP if sharing one Nginx machine across the team).

**Windows (PowerShell as Administrator):**
```powershell
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "`n127.0.0.1 app.react.local.com"
ping -n 1 app.react.local.com
```

**macOS / Linux:**
```bash
echo "127.0.0.1 app.react.local.com" | sudo tee -a /etc/hosts
```

### Step 2: Generate Local Trusted Cert (Once)

**Windows (PowerShell as Administrator):**
```powershell
mkcert -install
cd $env:USERPROFILE
mkcert app.react.local.com
```

**macOS / Linux:**
```bash
mkcert -install
mkcert app.react.local.com
```

This creates `app.react.local.com.pem` and `app.react.local.com-key.pem`.

### Step 3: Clone Repo, Copy Certs & Configure `.env`

**Ubuntu (WSL2) / macOS / Linux:**
```bash
git clone https://github.com/Aditya-883/NginX-Setup.git nginx-edge
cd nginx-edge
mkdir -p certs

# Copy the two .pem files into certs/ (WSL2 example — replace <USER> with your Windows username)
cp /mnt/c/Users/<USER>/app.react.local.com.pem /mnt/c/Users/<USER>/app.react.local.com-key.pem certs/

cp .env.example .env
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/Aditya-883/NginX-Setup.git nginx-edge
cd nginx-edge
New-Item -ItemType Directory -Force -Path certs | Out-Null
Copy-Item "$env:USERPROFILE\app.react.local.com.pem", "$env:USERPROFILE\app.react.local.com-key.pem" certs\
Copy-Item .env.example .env
```

### Step 4: Start Nginx & Run Verification Checks

**Ubuntu (WSL2) / macOS / Linux:**
```bash
docker compose up -d --force-recreate nginx-edge

# 1. Confirm Nginx syntax is valid (0 warnings)
docker exec nginx-edge nginx -t

# 2. Confirm edge health (expect: OK)
curl -sk https://app.react.local.com/nginx-health

# 3. Confirm React CSP connect-src allows API Gateway & WebSockets
curl -skI https://app.react.local.com/ | grep -i content-security-policy

# 4. Confirm Keycloak JWKS proxy (expect: HTTP/2 200)
curl -skI https://app.react.local.com/keycloak/realms/app-realm/protocol/openid-connect/certs | head -n 5

# 5. Confirm Liferay subpath proxy (expect: Liferay HTML redirect)
curl -sk https://app.react.local.com/liferay/ | head -n 10
```

**Windows (PowerShell):**
```powershell
docker compose up -d --force-recreate nginx-edge
docker exec nginx-edge nginx -t
curl.exe -sk https://app.react.local.com/nginx-health
curl.exe -sk https://app.react.local.com/liferay/ | Select-Object -First 10
```

---

## Environment Variables (`.env`)

| Variable | Prod Default (`.env.example`) | Local Vite Dev Value | Purpose |
| :--- | :--- | :--- | :--- |
| `DOMAIN` | `app.react.local.com` | `app.react.local.com` | Single domain & cert filename prefix |
| `REACT_APP1_PRIMARY` | `dummy-react-1:80` | `host.docker.internal:5173` | Primary React upstream (`host:port`) |
| `REACT_APP1_SECONDARY_LINE` | `server dummy-react-2:80 max_fails=3 fail_timeout=30s;` | *(leave empty)* | Optional failover replica (leave blank for Vite dev) |
| `KEYCLOAK_UPSTREAM` | `192.168.1.12:8080` | `192.168.1.12:8080` | Keycloak `host:port` (no `http://` or trailing slash) |
| `LIFERAY_UPSTREAM` | `192.168.1.10:8080` | `192.168.1.10:8080` | Liferay `host:port` (no `http://` or trailing slash) |
| `REQ_RATE` | `20r/s` | `500r/s` | Nginx `limit_req` rate per IP |
| `REQ_BURST` | `40` | `1000` | Nginx `limit_req` burst capacity |
| `CONN_LIMIT` | `25` | `1000` | Max concurrent connections per IP (`limit_conn`) |
| `CSP_CONNECT_SRC` | `http://localhost:8090 wss://app.react.local.com` | Same as prod default | Allowed browser `fetch`/WebSocket origins (Liferay & Keycloak are same-origin `'self'`) |

---

## Team Integration Guide

### React Frontend Team
1. **Connect Vite to Nginx:** In `nginx-edge/.env`, set:
   ```env
   REACT_APP1_PRIMARY=host.docker.internal:5173
   REACT_APP1_SECONDARY_LINE=
   REQ_RATE=500r/s
   REQ_BURST=1000
   CONN_LIMIT=1000
   ```
   Then recreate Nginx: `docker compose up -d --force-recreate nginx-edge`.
2. **Allow the domain in `vite.config.js`:**
   ```js
   server: {
     host: true,
     port: 5173,
     allowedHosts: ['app.react.local.com']
   }
   ```
3. **Use these base URLs in React `.env`:**
   - **Keycloak:** `https://app.react.local.com/keycloak/realms/app-realm`
   - **Liferay (PKCE + Headless APIs):** `https://app.react.local.com/liferay` (e.g., `/liferay/o/c/clients/`)
   - **Spring Boot (via API Gateway):** `http://localhost:8090`

### Liferay Team
1. **Mandatory subpath setting:** Add the following to **`portal-ext.properties`** and restart Liferay so all Portal URLs, assets, and OAuth2 PKCE redirects prepend `/liferay`:
   ```properties
   portal.proxy.path=/liferay
   ```
2. **Trust proxy headers:** Ensure Tomcat's `RemoteIpValve` / Liferay honors `X-Forwarded-Proto: https` and `X-Forwarded-Host: app.react.local.com`.
3. **OAuth2 PKCE Redirect URIs:** Whitelist `https://app.react.local.com/...` in your Liferay OAuth2 application.

### Keycloak Team
1. Whitelist `https://app.react.local.com/*` in **Valid Redirect URIs** and **Web Origins** for client `react-app-1`.
2. Confirm silent SSO works during the Liferay PKCE flow so users aren't prompted to log in twice.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Liferay redirects to `/c` or `/o/...` (hitting React instead of Liferay) | `portal.proxy.path=/liferay` is missing in Liferay | Add `portal.proxy.path=/liferay` to `portal-ext.properties` and restart Liferay |
| `nginx-edge` exits on startup (`cannot load certificate`) | Missing `.pem` files in `certs/` | Verify `certs/app.react.local.com.pem` and `certs/app.react.local.com-key.pem` exist |
| Browser shows `ERR_CERT_AUTHORITY_INVALID` | `mkcert -install` not run on host OS | Run `mkcert -install` in Windows PowerShell as Admin and restart browser |
| Vite dev page throws `429` or `503` on reload | Prod rate limits (`20r/s`) are too low for Vite ES modules | Set `REQ_RATE=500r/s`, `REQ_BURST=1000`, `CONN_LIMIT=1000` in `.env` and recreate container |
| `curl -skI https://app.react.local.com/liferay/` returns `500` | Liferay's root JSP rejects `HEAD /` (`-I`) | Test with `GET` instead: `curl -sk https://app.react.local.com/liferay/ \| head -n 10` |
| `502 Bad Gateway` on `/keycloak/` or `/liferay/` | Upstream IP/port unreachable from Docker | Verify `KEYCLOAK_UPSTREAM` / `LIFERAY_UPSTREAM` is running and reachable from your machine |
