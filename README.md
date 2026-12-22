# Owncast on a VPS

Owncast + Caddy (automatic HTTPS) via Docker Compose. Works on any VPS with Docker, x86_64 or arm64.

## Sizing

- 1–2 vCPU and 1–2 GB RAM is plenty; Owncast passes the stream through without transcoding.
- Bandwidth is the real limit: egress = bitrate × viewers. 1.5 TB/month ≈ 1,100 viewer-hours at 3 Mbps (720p) or ~555 viewer-hours at 6 Mbps (1080p60).
- If your provider reclaims idle instances, keep the box above its idle thresholds or use a provider that doesn't.

## Deploy

1. Point a DNS `A` record (e.g. `stream.yourdomain.com`) at the VPS IP.
2. Open inbound ports: `80/tcp`, `443/tcp`, `443/udp`, `1935/tcp` (plus SSH) in both the provider firewall and the host firewall.
3. On the VPS:

   ```bash
   cp .env.example .env && nano .env   # set DOMAIN=
   docker compose up -d
   docker compose logs -f caddy        # wait for the certificate
   ```

## First login

- Admin: `https://$DOMAIN/admin` — default `admin` / `abc123`.
- **Immediately** change the admin password and the stream key (Configuration → Server Setup → Stream Keys). Rules: 8+ chars, upper/lower/digit, no dash.
- Default stream key is also `abc123`.

## OBS

- Service: Custom
- Server: `rtmp://$DOMAIN:1935/live`
- If the domain sits behind a CDN proxy (e.g. Cloudflare orange cloud), RTMP will not pass through: use a DNS-only hostname pointing straight at the origin for OBS.
- Stream key: your new stream key
- Keep it pass-through: set resolution/bitrate in OBS (720p ~2.5–3 Mbps, 1080p60 ~6 Mbps) and don't add transcoded variants in Owncast → Configuration → Video.

## Ops

- Data/config/chat DB: `./data` (back it up).
- Update: `docker compose pull && docker compose up -d`.
- 1935 is open to the internet; the stream key is the only gate. Tighten with a firewall rule to your IP if it's stable.

## Restricting viewers

Owncast has no viewer accounts; put auth in the Caddy in front. Basic auth covers the page, HLS, chat and `/admin`:

```
stream.example.com {
    basic_auth {
        viewer <argon2id-or-bcrypt-hash>
    }
    reverse_proxy owncast:8080
}
```

Generate a hash with `caddy hash-password` (inside the Caddy container: `docker compose exec caddy caddy hash-password`), paste it into the Caddyfile, then reload Caddy (`docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile`). OBS publishing still uses the Owncast stream key, not this login.

## Using an existing reverse proxy

If the VPS already runs a reverse proxy on ports 80/443, keep the bundled Caddy off and route the existing proxy to Owncast instead. On the server, create `docker-compose.override.yml` next to `docker-compose.yml` (CI does not overwrite it):

```yaml
services:
  caddy:
    profiles: ["disabled"]
  owncast:
    networks:
      default: {}
      proxy: {}
networks:
  proxy:
    external: true
    name: <existing-proxy-network>   # e.g. the compose network of your other proxy stack
```

Then add a site block to the existing proxy:

```
stream.example.com {
    reverse_proxy owncast:8080
}
```

The existing proxy must already be on `<existing-proxy-network>` so it can resolve `owncast`.

## CI deploy (GitHub Actions)

`.github/workflows/deploy.yml` runs on pushes to `main` that touch `docker-compose.yml`, `Caddyfile`, or the workflow itself, and on manual dispatch. It syncs those two files to `~/owncast` on the VPS, writes `~/owncast/.env` from the `DOMAIN` secret, then runs `docker compose pull && docker compose up -d`. It never touches `~/owncast/data`.

Repository secrets (Settings → Secrets and variables → Actions → Secrets):

| Secret | Value |
|---|---|
| `DEPLOY_HOST` | VPS public IP or hostname |
| `DEPLOY_USER` | SSH user that can run `docker compose` without sudo (e.g. `ubuntu`) |
| `DEPLOY_SSH_KEY` | Private key (full PEM/OpenSSH text) for that user; generate a passphrase-less deploy key |
| `DEPLOY_KNOWN_HOSTS` | Full output of `ssh-keyscan -H <host>` (verifies the host key) |
| `DOMAIN` | Public hostname for Owncast, e.g. `stream.example.com` |

One-time VPS setup:

- Docker Engine + Compose plugin installed; deploy user added to the `docker` group (`sudo usermod -aG docker "$USER"`, then reconnect).
- Deploy key: `ssh-keygen -t ed25519 -f deploy_key -N "" -C github-actions`, append `deploy_key.pub` to `~/.ssh/authorized_keys` on the VPS, paste `deploy_key` contents into `DEPLOY_SSH_KEY`.
- `ssh-keyscan -H <host>` run locally, output pasted into `DEPLOY_KNOWN_HOSTS`.
- DNS `A` record for `DOMAIN` → VPS IP; provider and host firewalls open `80/tcp`, `443/tcp`, `443/udp`, `1935/tcp`. SSH port 22 is assumed by the workflow.
