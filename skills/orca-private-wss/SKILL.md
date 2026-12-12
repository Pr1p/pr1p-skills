---
name: orca-private-wss
description: "Set up a self-hosted fixed-IP Nginx WSS reverse proxy and outbound reverse tunnel for Orca Mobile remote pairing (no Tailscale VPN slot conflict, no public IP required on desktop, low-latency cellular access). Use when the user asks to configure a custom wss:// endpoint for Orca desktop/mobile, fix mobile VPN slot conflicts, deploy Nginx WebSocket proxying for Orca port 6768, or troubleshoot Orca custom WSS connections. Also trigger on Chinese requests such as Orca 自定义 wss、手机连家里电脑、不占手机 VPN 槽位、Orca 私有中继、Nginx WebSocket 反代 6768、frp/autossh 反向隧道配 Orca。"
---

# Orca Private WSS Relay Setup (`orca-private-wss`)

Automates deploying a clean, secure **fixed-IP VPS + Nginx TLS 1.3 WSS reverse proxy + loopback-only outbound reverse tunnel** so Orca Mobile can connect to a desktop behind NAT over cellular or any Wi-Fi — **without occupying the phone's single VPN slot (no Tailscale required) and without exposing the desktop directly to the public internet**.

## Architecture

```text
Phone (4G/5G / Any Wi-Fi, 0 VPN slot used)
  │  wss://<domain>  (TLS 1.3 / TCP 443)
  ▼
Public Fixed-IP VPS (Nginx 443)
  │  proxy_pass http://127.0.0.1:16768  (loopback only, NOT public)
  ▼
Outbound Reverse Tunnel (frp or autossh -R)
  │  Desktop initiates outbound connection (works behind home/office NAT)
  ▼
Desktop Orca Runtime (127.0.0.1:6768)
```

## Mandatory Pre-Flight Interview (Ask Before Modifying Anything)

Before running remote commands or editing files, collect any missing values concisely in ONE message:
1. **Custom domain** (e.g. `orca-relay.example.com`) — confirm its DNS `A` record already points to the VPS fixed public IP.
2. **VPS SSH target** (e.g. `root@203.0.113.10` or an SSH config alias) and whether `nginx` / `certbot` are installed.
3. **Tunnel preference**: `frp` (recommended for long-term stability & auto-reconnect) or `autossh` (fastest 1-command bring-up).
4. **Local Orca port**: default is `6768`; verify locally before binding the tunnel.

Never invent, hardcode, or log passwords, private keys, or secrets.

## Security & Safety Non-Negotiables

1. **Loopback-only tunnel bind**: The VPS tunnel port (default `16768`) MUST bind strictly to `127.0.0.1` (`127.0.0.1:16768`). Never expose `16768` or `6768` directly on public firewall rules (`0.0.0.0`).
2. **Zero collateral damage on VPS Nginx**: Write a dedicated site file (e.g. `/etc/nginx/conf.d/orca-wss.conf` or `/etc/nginx/sites-available/orca-wss.conf`). Always run `nginx -t` and confirm exit code `0` BEFORE `systemctl reload nginx`. Never overwrite unrelated server blocks.
3. **Four mandatory WebSocket directives** (see [`references/nginx-orca-wss.conf`](references/nginx-orca-wss.conf)):
   - `proxy_http_version 1.1;` with `Upgrade` and `Connection $connection_upgrade;`
   - `proxy_read_timeout 3600s;` and `proxy_send_timeout 3600s;` (prevents Nginx's 60s idle drop when the phone sleeps)
   - `proxy_buffering off;` (eliminates streaming/terminal echo lag)
   - `client_max_body_size 16m;` (fits Orca's 8 MiB frame cap and mobile image attachments)

## Step-by-Step Execution Workflow

### Step 1 — Verify Local Orca Runtime Port
Detect whether local Orca is listening on `6768` (or a custom port):
- **Windows (PowerShell)**: `Get-NetTCPConnection -LocalPort 6768 -State Listen -ErrorAction SilentlyContinue`
- **macOS / Linux**: `lsof -iTCP:6768 -sTCP:LISTEN -n -P` (or `ss -tlnp | grep 6768`)

If Orca is not running yet, ask the user to open Orca desktop before end-to-end verification.

### Step 2 — Check DNS & TLS Certificate on the VPS
1. Verify DNS resolution matches the VPS public IP (`dig +short <domain>` or `nslookup <domain>`).
2. Check if a valid certificate already exists for `<domain>` under `/etc/letsencrypt/live/<domain>/` (or user-managed cert path).
3. If no certificate exists, obtain one with Certbot (`certbot certonly --nginx -d <domain>` or `--webroot`), ensuring port `80`/`443` are reachable.

### Step 3 — Deploy Nginx WSS Reverse Proxy
1. Adapt [`references/nginx-orca-wss.conf`](references/nginx-orca-wss.conf) with the user's `<domain>`, certificate paths, and loopback tunnel port (`16768`).
2. Check whether `map $http_upgrade $connection_upgrade` is already defined in `/etc/nginx/nginx.conf` or another `conf.d/*.conf` file to avoid duplicate `map` declarations.
3. Run `nginx -t`. Only if it passes, reload Nginx (`systemctl reload nginx` or `nginx -s reload`).

### Step 4 — Bring Up Outbound Reverse Tunnel (Desktop → VPS)
Choose the user's preferred tunnel:

- **Option A — `frp` (recommended for 24/7 persistence)**:
  - Ensure `frps` runs on the VPS with token authentication (`auth.token` generated securely) and binds the proxy on `127.0.0.1:16768` (or firewall-blocks `16768` externally).
  - Configure desktop `frpc.toml` using [`references/frpc.toml`](references/frpc.toml), pointing `localIP = "127.0.0.1"`, `localPort = 6768`, `remotePort = 16768`.
  - Optionally install a background service (`systemd` on Linux, `launchd` LaunchAgent on macOS, or Task Scheduler / NSSM on Windows) so the tunnel survives reboots.

- **Option B — `autossh` (zero extra server software)**:
  - Verify `GatewayPorts no` (default) on VPS `/etc/ssh/sshd_config` so `-R 127.0.0.1:16768:...` stays loopback-only.
  - Launch:
    ```bash
    autossh -M 0 -N \
      -o "ServerAliveInterval 30" \
      -o "ServerAliveCountMax 3" \
      -o "ExitOnForwardFailure yes" \
      -R 127.0.0.1:16768:127.0.0.1:6768 <user>@<vps-ip>
    ```

### Step 5 — End-to-End Verification Gate
Do NOT declare done until ALL 4 checks pass:
1. **VPS loopback listener**: `ss -tlnp | grep 127.0.0.1:16768` confirms the tunnel listens ONLY on loopback (`127.0.0.1`, not `0.0.0.0`).
2. **Nginx health**: `nginx -t` passes cleanly and `443` serves a valid TLS certificate for `<domain>`.
3. **WebSocket upgrade probe**: Test `https://<domain>` with WebSocket upgrade headers (`curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" https://<domain>/`) and confirm the request reaches Orca (not a Nginx `502 Bad Gateway` or `400` stripped-upgrade error).
4. **No leaked secrets**: Never print raw tokens, private keys, or SSH passphrases in the final report.

### Step 6 — Final Handoff Instructions for the User
Give the user the exact 2-line Orca setup:
- **New mobile pairing**: Desktop Orca → **Settings → Mobile Pairing → LAN (局域网) → Network (网络) → Use custom address…** → enter `wss://<domain>` → scan pairing code on mobile.
- **Already paired phone (zero re-pairing!)**: On Orca Mobile → tap `⋯` on the existing host card → **Edit host (编辑主机) → Address (地址)** → replace with `wss://<domain>`. Existing pairing token stays valid automatically.

## Troubleshooting Cheat Sheet
- **Drops every 60 seconds**: Missing `proxy_read_timeout 3600s` / `proxy_send_timeout 3600s`, or an upstream CDN/proxy in front of Nginx has a short WS idle timeout.
- **HTTP 400 on WebSocket connect**: Missing `proxy_http_version 1.1` or `Upgrade` / `Connection` headers.
- **502 Bad Gateway**: Reverse tunnel is down or desktop Orca is closed (check `127.0.0.1:16768` on VPS and `127.0.0.1:6768` on desktop).
- **413 Request Entity Too Large when sending images from phone**: Missing `client_max_body_size 16m;`.
