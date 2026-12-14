# Nginx Edge Reverse Proxy (`nginx-edge`)

Dockerized **Nginx (`nginx:1.27-alpine`)** edge reverse proxy serving React frontend apps, the same-origin Keycloak proxy, and Liferay DXP over trusted local HTTPS (HTTP/2) using `.env`-driven `envsubst` templates.

> **Scope Boundary:** `nginx-edge` fronts **React (`https://app.react.local.com`)**, **Keycloak (`/keycloak/`)**, and **Liferay (`https://liferay.react.local.com`)**. All Spring Boot business APIs (`/api/**`) are routed through `api-gateway` (`http://localhost:8090`), never through Nginx.

---

## Architecture & Routing

| Public Endpoint | Upstream (`.env`) | Purpose |
| :--- | :--- | :--- |
| `http://*:80` | `301` → `https://$host$request_uri` | Automatic HTTPS redirect |
| `https://app.react.local.com/` | `REACT_APP1_PRIMARY` / `SECONDARY` | React App 1 (`least_conn` + passive failover + Vite HMR WebSockets) |
| `https://app.react.local.com/keycloak/` | `KEYCLOAK_UPSTREAM` (`192.168.1.12:8080`) | Same-origin Keycloak OIDC & JWKS proxy (`128k/256k` buffers) |
| `https://app.react.local.com/nginx-health` | Nginx local | Edge health probe (`200 OK`) |
| `https://liferay.react.local.com/` | `LIFERAY_UPSTREAM` (`192.168.1.10:8080`) | Liferay Portal & Headless OAuth2 PKCE edge (`100m` uploads, no strict React CSP) |

### Key Features
- **HTTPS Edge Termination (TLS 1.2/1.3 & HTTP/2):** Single multi-SAN `mkcert` certificate covering both `app.react.local.com` and `liferay.react.local.com`.
- **Same-Origin `/keycloak/` Proxy:** Routes `https://app.react.local.com/keycloak/` → `KEYCLOAK_UPSTREAM` with `128k/256k` proxy buffers to prevent `502` errors on large OIDC cookies and eliminate the need for a Vite `/keycloak` proxy.
- **Dedicated Liferay Subdomain (`liferay.react.local.com`):** Supports direct React ↔ Liferay OAuth2 PKCE and native Liferay RBAC without React's strict CSP or `X-Frame-Options: DENY` breaking Liferay.
- **`.env`-Configurable Rate Limits & CSP:** `REQ_RATE`, `REQ_BURST`, `CONN_LIMIT`, and `CSP_CONNECT_SRC` are injected automatically via `envsubst` at container startup.
- **Modular & Zero-Secret:** Shared `snippets/` make it simple to add `app-react-2` through `app-react-4`; `.env` and `certs/*.pem` are gitignored.

---

## Folder Structure

```text
nginx-edge/
├── .env.example                          # Template with prod defaults & Vite dev notes (copy to .env)
├── .gitattributes                        # Enforces LF line endings across Windows & WSL2
├── .gitignore                            # Ignores .env and certs/*.pem
├── docker-compose.yml                    # nginx-edge (:80/:443) + dummy SPA test replicas
├── nginx.conf                            # Global worker, gzip, and JSON logging config
├── README.md
├── certs/                                # Local mkcert .pem files (never committed)
├── dummy-app/                            # Built-in 2-replica SPA pages for smoke testing
├── snippets/
│   ├── proxy-params.conf                 # Common proxy headers, HTTP/1.1, WebSocket upgrade, timeouts
│   ├── security-headers.conf             # HSTS, X-Content-Type-Options, Referrer-Policy, X-Frame-Options
│   └── ssl-params.conf                   # TLS 1.2/1.3 ciphers and session settings
└── templates/
    └── app-react-1.conf.template         # envsubst template (rate zones, CSP, /keycloak/, /, Liferay)
```

---

## Prerequisites

1. **Docker Desktop** installed and running.
2. **`mkcert`** installed locally (for trusted HTTPS without browser warnings):
   - **Windows (PowerShell as Admin):** `winget install FiloSottile.mkcert` (or `choco install mkcert`)
   - **macOS:** `brew install mkcert`
   - **Ubuntu/Debian:** `sudo apt install libnss3-tools && brew install mkcert` (or download from GitHub releases)
3. **Administrator / `sudo` access** (one-time) to map the local domains in your `hosts` file.

---

## Step-by-Step Setup

### Step 1: Map Local Domains in `hosts`

Use `127.0.0.1` if you are running `nginx-edge` on your own machine. If your team shares one central Nginx machine on the LAN, replace `127.0.0.1` with that machine's LAN IP.

**Windows (PowerShell as Administrator):**
```powershell
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "`n127.0.0.1 app.react.local.com"
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "127.0.0.1 liferay.react.local.com"

# Verify resolution
ping -n 1 app.react.local.com
ping -n 1 liferay.react.local.com
```

**macOS / Linux:**
```bash
echo "127.0.0.1 app.react.local.com liferay.react.local.com" | sudo tee -a /etc/hosts
```

### Step 2: Generate ONE Multi-SAN `mkcert` Certificate (Once)

> **Important:** Always pass `-cert-file` and `-key-file` explicitly. Without them, `mkcert` names multi-domain files `app.react.local.com+1.pem`, which Nginx will not find.

**Windows (PowerShell as Administrator):**
```powershell
mkcert -install
cd $env:USERPROFILE
mkcert -cert-file app.react.local.com.pem -key-file app.react.local.com-key.pem app.react.local.com liferay.react.local.com
```

**macOS / Linux:**
```bash
mkcert -install
mkcert -cert-file app.react.local.com.pem -key-file app.react.local.com-key.pem app.react.local.com liferay.react.local.com
```

### Step 3: Clone Repo, Copy Certs & Configure `.env`

**Ubuntu (WSL2) / macOS / Linux:**
```bash
git clone <nginx-edge-repo-url> nginx-edge
cd nginx-edge
mkdir -p certs

# Copy the two .pem files generated in Step 2 into certs/
# (WSL2 example — replace <USER> with your Windows username)
cp /mnt/c/Users/<USER>/app.react.local.com.pem /mnt/c/Users/<USER>/app.react.local.com-key.pem certs/

# Confirm both domains are inside the cert
openssl x509 -in certs/app.react.local.com.pem -noout -text | grep -A1 "Subject Alternative Name"
# Expected: DNS:app.react.local.com, DNS:liferay.react.local.com

# Create your local .env from the template
cp .env.example .env
```

**Windows (PowerShell):**
```powershell
git clone <nginx-edge-repo-url> nginx-edge
cd nginx-edge
New-Item -ItemType Directory -Force -Path certs | Out-Null
Copy-Item "$env:USERPROFILE\app.react.local.com.pem", "$env:USERPROFILE\app.react.local.com-key.pem" certs\
Copy-Item .env.example .env
```

### Step 4: Start Nginx & Run Verification Checks

```bash
docker compose up -d --force-recreate nginx-edge

# 1. Confirm Nginx syntax is valid
docker exec nginx-edge nginx -t

# 2. Confirm edge health (expect: OK)
curl -sk https://app.react.local.com/nginx-health

# 3. Confirm CSP connect-src allows API Gateway, Liferay, and WebSockets
curl -skI https://app.react.local.com/ | grep -i content-security-policy

# 4. Confirm Keycloak JWKS proxy (expect: HTTP/2 200)
curl -skI https://app.react.local.com/keycloak/realms/app-realm/protocol/openid-connect/certs | head -n 5

# 5. Confirm Liferay proxy responds over HTTPS (expect Liferay HTML redirect to /c)
curl -sk https://liferay.react.local.com/ | head -n 10
```

---

## Environment Variables (`.env`)

| Variable | Prod Default (`.env.example`) | Local Vite Dev Value | Purpose |
| :--- | :--- | :--- | :--- |
| `DOMAIN` | `app.react.local.com` | `app.react.local.com` | Primary React domain & cert filename prefix |
| `REACT_APP1_PRIMARY` | `dummy-react-1:80` | `host.docker.internal:5173` | Primary React upstream (`host:port`) |
| `REACT_APP1_SECONDARY_LINE` | `server dummy-react-2:80 max_fails=3 fail_timeout=30s;` | *(leave empty)* | Optional failover replica (leave blank for Vite dev) |
| `KEYCLOAK_UPSTREAM` | `192.168.1.12:8080` | `192.168.1.12:8080` | Keycloak `host:port` (no `http://` or trailing slash) |
| `LIFERAY_DOMAIN` | `liferay.react.local.com` | `liferay.react.local.com` | Liferay virtual host served over HTTPS |
| `LIFERAY_UPSTREAM` | `192.168.1.10:8080` | `192.168.1.10:8080` | Liferay `host:port` (no `http://` or trailing slash) |
| `REQ_RATE` | `20r/s` | `500r/s` | Nginx `limit_req` rate per IP |
| `REQ_BURST` | `40` | `1000` | Nginx `limit_req` burst capacity |
| `CONN_LIMIT` | `25` | `1000` | Max concurrent connections per IP (`limit_conn`) |
| `CSP_CONNECT_SRC` | `http://localhost:8090 https://liferay.react.local.com wss://app.react.local.com` | Same as prod default | Allowed browser `fetch`/WebSocket origins in CSP |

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
   - **Liferay (PKCE + Headless APIs):** `https://liferay.react.local.com`
   - **Spring Boot (via API Gateway):** `http://localhost:8090`

### Liferay Team
1. Ensure `portal-ext.properties` honors reverse-proxy headers so Liferay generates `https://liferay.react.local.com/...` redirects instead of `http://192.168.1.10:8080/...`:
   - Configure Tomcat's `RemoteIpValve` (or Liferay proxy settings) to trust `X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Forwarded-Port`.
2. In Liferay **Portal Settings → CORS** and your **OAuth2 PKCE Application**, allow origin `https://app.react.local.com` and the React callback Redirect URI.

### Keycloak Team
1. Whitelist `https://app.react.local.com/*` in **Valid Redirect URIs** and **Web Origins** for client `react-app-1`.
2. Confirm silent SSO works when React initiates the Liferay OAuth2 PKCE flow so users are not prompted to log in twice.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `nginx-edge` exits on startup (`cannot load certificate`) | `mkcert` created `app.react.local.com+1.pem` or certs are missing | Re-run `mkcert` with `-cert-file` and `-key-file` flags and copy both `.pem` files to `certs/` |
| Browser shows `ERR_CERT_AUTHORITY_INVALID` | `mkcert -install` was not run on the host OS | Run `mkcert -install` in **Windows PowerShell as Admin** (or macOS terminal) and restart your browser |
| Vite dev page throws `429` or `503` on reload | Prod rate limits (`20r/s`) are too low for Vite ES modules | Set `REQ_RATE=500r/s`, `REQ_BURST=1000`, `CONN_LIMIT=1000` in `.env` and recreate container |
| Browser console blocks `fetch` to `:8090` or Liferay | `CSP_CONNECT_SRC` missing the target origin | Verify `CSP_CONNECT_SRC` in `.env` includes both `http://localhost:8090` and `https://liferay.react.local.com` |
| `curl -skI https://liferay.react.local.com/` returns `500` | Liferay's root JSP rejects `HEAD /` (`-I`) | Test with `GET` instead: `curl -sk https://liferay.react.local.com/ \| head -n 10` |
| `502 Bad Gateway` on `/keycloak/` or Liferay | Upstream IP/port unreachable from Docker | Confirm `KEYCLOAK_UPSTREAM` / `LIFERAY_UPSTREAM` is running and reachable from your machine |