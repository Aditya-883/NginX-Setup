# Nginx Edge Reverse Proxy (`nginx-edge`)

Dockerized **Nginx (`nginx:1.27-alpine`)** edge reverse proxy serving React frontend apps over trusted local HTTPS (`https://app.react.local.com`) with HTTP/2, security headers, load balancing, zero-downtime failover, `.env`-configurable rate limiting, and a same-origin `/keycloak/` proxy.

> **Scope Boundary:** `nginx-edge` fronts **React apps and the Keycloak login proxy (`/keycloak/`)** only. All backend APIs (`/o/c/**`, `/o/headless-delivery/**`, `/api/**`) go through `api-gateway` (`http://localhost:8090`), never through Nginx.

## Architecture & Core Features

- **HTTPS Edge Termination:** HTTP (`:80`) permanently redirects (`301`) to HTTPS (`:443`) with HTTP/2 and `mkcert`-trusted local certificates.
- **Same-Origin `/keycloak/` Proxy:** Routes `https://app.react.local.com/keycloak/` → `KEYCLOAK_UPSTREAM` with `128k/256k` proxy buffers (prevents `502` on large OIDC cookies and removes the need for a Vite `/keycloak` proxy).
- **Load Balancing & Failover:** `least_conn` across primary/secondary React upstreams (or a single Vite dev server via `host.docker.internal:5173`).
- **Configurable Rate Limits & CSP:** `REQ_RATE`, `REQ_BURST`, `CONN_LIMIT`, and `CSP_CONNECT_SRC` are injected via `envsubst` from `.env` at container startup.

## Folder Structure

```text
nginx-edge/
├── .env.example                          # Copy to .env (strict prod defaults + dev notes)
├── .gitattributes                        # Enforces LF line endings across Windows & WSL2
├── .gitignore                            # Ignores .env and certs/*.pem
├── docker-compose.yml                    # nginx-edge (:80/:443) + dummy SPA replicas
├── nginx.conf                            # Global worker, gzip, and logging config
├── README.md
├── certs/                                # Local mkcert .pem files (never committed)
├── dummy-app/                            # Built-in 2-replica SPA test pages
├── snippets/
│   ├── proxy-params.conf
│   ├── security-headers.conf
│   └── ssl-params.conf
└── templates/
    └── app-react-1.conf.template         # envsubst template (rate zones, CSP, /keycloak/, /)
```

## Quick Start (Windows PowerShell & Ubuntu WSL2)

**Prerequisites:** Docker Desktop running, `mkcert` installed on Windows, and `127.0.0.1 app.react.local.com` in `C:\Windows\System32\drivers\etc\hosts`.

### 1. Generate Local Trusted Certs (Windows PowerShell as Admin, once)
```powershell
mkcert -install
mkcert app.react.local.com
```
Copy `app.react.local.com.pem` and `app.react.local.com-key.pem` into `nginx-edge/certs/`.

### 2. Configure `.env` & Start

**Ubuntu (WSL2) / macOS / Linux:**
```bash
git clone <repo-url> nginx-edge
cd nginx-edge
cp .env.example .env
docker compose up -d
```

**Windows (PowerShell):**
```powershell
git clone <repo-url> nginx-edge
cd nginx-edge
Copy-Item .env.example .env
docker compose up -d
```

### 3. Verify Health & Configuration
```bash
docker exec nginx-edge nginx -t
curl -sk https://app.react.local.com/nginx-health
```
Expected response: `OK`.

## Environment Variables (`.env`)

| Variable | Prod Default (`.env.example`) | Local Vite Dev Value | Purpose |
| :--- | :--- | :--- | :--- |
| `DOMAIN` | `app.react.local.com` | `app.react.local.com` | Server name & cert filename prefix |
| `REACT_APP1_PRIMARY` | `dummy-react-1:80` | `host.docker.internal:5173` | Primary React upstream |
| `REACT_APP1_SECONDARY_LINE` | `server dummy-react-2:80 ...;` | *(empty)* | Optional failover replica (leave empty for Vite) |
| `KEYCLOAK_UPSTREAM` | `192.168.1.12:8080` | `192.168.1.12:8080` | Keycloak host:port (no `http://` or trailing slash) |
| `REQ_RATE` | `20r/s` | `500r/s` | Nginx `limit_req` rate per IP |
| `REQ_BURST` | `40` | `1000` | Nginx `limit_req` burst capacity |
| `CONN_LIMIT` | `25` | `1000` | Max concurrent connections per IP (`limit_conn`) |
| `CSP_CONNECT_SRC` | `http://localhost:8090 wss://app.react.local.com` | `http://localhost:8090 wss://app.react.local.com` | Allowed browser `fetch`/WebSocket origins in CSP |

> **Frontend Vite Dev Tip:** Because Vite serves hundreds of small ES modules on initial page load, set `REQ_RATE=500r/s`, `REQ_BURST=1000`, and `CONN_LIMIT=1000` in your local `.env`, and point `REACT_APP1_PRIMARY=host.docker.internal:5173` (with `REACT_APP1_SECONDARY_LINE=` blank).

## Verification Checks

```bash
# 1. Confirm CSP connect-src includes API Gateway & HMR WebSocket
curl -skI https://app.react.local.com/ | grep -i content-security-policy

# 2. Confirm /keycloak/ proxies cleanly to Keycloak JWKS (expect HTTP/2 200)
curl -skI https://app.react.local.com/keycloak/realms/app-realm/protocol/openid-connect/certs | head -n 5
```
