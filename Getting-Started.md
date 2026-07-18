# Getting Started

## Requirements

- A machine with Docker + Docker Compose.
- A domain with HTTPS in front of the app (OAuth redirect URIs require HTTPS).
  Any reverse proxy works; the repo ships Traefik labels.
- Optionally, a GPU for local AI — **not required**; a cloud API key works fine.

## Install

```bash
git clone https://github.com/Paco5687/GlucoPilot.git glucopilot
cd glucopilot
cp .env.example .env
```

Edit `.env`:

- `APP_SECRET_KEY` — set a long random string (keep it stable).
- `APP_PUBLIC_URL` — your HTTPS URL.
- Reverse-proxy settings (`TRAEFIK_*`) or adapt to nginx/Caddy — see
  [`docs/DEPLOY.md`](https://github.com/Paco5687/GlucoPilot/blob/main/docs/DEPLOY.md).

Everything else — integration credentials, AI provider — is entered later in the
app's **Settings** page and stored in the database.

```bash
docker compose up -d --build
```

Open your `APP_PUBLIC_URL`. On first visit you create the admin username and
password (stored only as an Argon2id hash).

## First steps in the app

1. **Settings → AI** — pick a provider and paste a key (or point at a local model).
2. **Connections** — connect your data sources (see [[Connecting Data Sources]]).
3. Let the background sync run; the Dashboard and Explorer fill in.

## Forgot your password?

The login page has a reset flow, or from the server:

```bash
docker compose exec glucopilot python -m server.reset_password
```

## Backups

All state lives in the `glucopilot_data` Docker volume:

```bash
docker run --rm -v glucopilot_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/glucopilot-backup.tar.gz -C /data .
```
