# WikiCafé Admin Guide — SODOTO Credential Platform

**Version:** 1.0  
**Docker images:** `ghcr.io/marpie1/rcn-sodoto-proxy`, `ghcr.io/marpie1/rcn-sodoto-wiki`  
**GitHub:** https://github.com/marpie1/rcn-sodoto  
**Contact:** Marc Pierson / Relocalizing Creativity Network

---

## Overview

SODOTO is a credential issuing platform. It runs three Docker containers:

| Container | Image | Purpose |
|-----------|-------|---------|
| `proxy`   | `ghcr.io/marpie1/rcn-sodoto-proxy` | Serves the issuer tool; handles wiki writes and Anthropic API |
| `wiki`    | `ghcr.io/marpie1/rcn-sodoto-wiki` | FedWiki server hosting learner portfolio pages |
| `caddy`   | `caddy:latest` (standard image) | HTTPS reverse proxy; handles TLS via Let's Encrypt automatically |

Pre-built images are on GitHub Container Registry — no build step needed.

---

## Prerequisites

- Docker Engine 24+ and Docker Compose V2
- Two DNS A records pointing to your server's public IP:
  - `sodoto.your-domain.net` — the issuer tool / API proxy
  - `wiki.your-domain.net` — the FedWiki learner portfolio server
- Ports 80 and 443 open in your firewall
- An Anthropic API key — https://console.anthropic.com/

---

## 1. Get the deployment files

```bash
git clone https://github.com/marpie1/rcn-sodoto.git
cd rcn-sodoto
```

---

## 2. Generate a shared secret

```bash
openssl rand -hex 32
```

Save the output — this is your `SODOTO_PROXY_SECRET`. **Share it with Marc** so he can verify the issuer tool connects correctly.

---

## 3. Configure environment

```bash
cp .env.example .env
nano .env
```

Fill in all four values:

```env
PROXY_URL=https://sodoto.your-domain.net    # ← your actual sodoto domain
WIKI_SITE=localhost                          # ← leave as-is
ANTHROPIC_API_KEY=sk-ant-your-key-here
SODOTO_PROXY_SECRET=<output from step 2>
```

---

## 4. Configure your domains in Caddyfile

Edit `Caddyfile` — replace the two placeholder domains with your real ones:

```
sodoto.your-domain.net {
    reverse_proxy proxy:8765
}

wiki.your-domain.net {
    reverse_proxy wiki:3000
}
```

---

## 5. Start

```bash
docker compose up -d
```

Docker pulls the pre-built images and starts all three containers. Caddy fetches TLS certificates automatically on the first HTTPS request — DNS must be live before this step.

---

## 6. Verify

```bash
docker compose ps
```

All three containers should show `Up`. Then:

```bash
# Issuer tool should load
curl https://sodoto.your-domain.net/tools/sodoto-issuer.html

# FedWiki should respond
curl https://wiki.your-domain.net
```

---

## 7. First use — issuer claims the wiki

The first time an issuer opens the wiki domain, they should claim it:
1. Open `https://wiki.your-domain.net` in a browser
2. Click the padlock icon (top-right)
3. Select **"Claim this wiki"**

This is done once. Portfolio pages are created automatically when credentials are issued.

---

## 8. How it works for issuers

Issuers open `https://sodoto.your-domain.net/tools/sodoto-issuer.html` in their browser. The tool connects to the proxy automatically — no manual configuration needed. At signing time, the issuer pastes their private key seed into the browser. **The key is never sent to the server.**

---

## 9. Updating

```bash
cd rcn-sodoto
git pull                    # get latest compose file
docker compose pull         # pull updated images
docker compose up -d        # restart with new images
```

Learner portfolio data in the `wiki-data` volume is never affected by updates.

---

## 10. Backups

```bash
docker run --rm \
  -v rcn-sodoto_wiki-data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/wiki-data-$(date +%Y%m%d).tar.gz -C /data .
```

---

## Troubleshooting

**Caddy can't get a TLS certificate** — check that DNS is live and ports 80/443 are open:
```bash
docker logs rcn-sodoto-caddy-1
```

**Issuer tool can't connect** — verify `PROXY_URL` in `.env` matches your Caddyfile domain exactly.

**Wiki not writing pages** — check `SODOTO_PROXY_SECRET` matches between `.env` and what Marc has configured.

```bash
docker logs rcn-sodoto-proxy-1
docker logs rcn-sodoto-wiki-1
```

---

## Image registry

```
ghcr.io/marpie1/rcn-sodoto-proxy:latest
ghcr.io/marpie1/rcn-sodoto-wiki:latest
```

Source: https://github.com/marpie1/rcn-sodoto  
Contact: Marc Pierson, Relocalizing Creativity Network
