# Pelex Cloudflare Backend Configuration

This repository is migrating the existing Pelex backend to the existing Cloudflare Worker:

- Worker: `pelex-edge-shield`
- Public API base: `https://pelex-edge-shield.pelumiephraim9.workers.dev`
- Website origin: `https://pelex.tech`
- GitHub deployment branch: `main`
- Supabase project and existing database: retain unchanged

## Important deployment gate

**Migration status:** `worker.js` now answers `GET /health` directly from Cloudflare and reports which core backend secrets are present. The other application routes are not yet migrated: they still require the legacy upstream path. Do not point `ORIGIN_URL` at the Worker itself; that would create a self-proxy loop. The website URL is an allowed browser origin, not a backend origin. Do not switch the frontend API URL until the remaining routes have been ported and tested.

The repository's root `server.js` is the current full backend implementation. It uses Node HTTP server APIs, filesystem access, dynamic module loading, DNS and network modules, and background-job startup. Those APIs cannot simply be run by a Cloudflare Worker by changing the entry-point filename. The migration must port request handlers and replace unsupported runtime services before production traffic is switched.

## Cloudflare dashboard values

Open **Workers & Pages → pelex-edge-shield → Settings → Variables and Secrets**.

### Website origin

Set the plain-text variable:

| Name | Value |
|---|---|
| `ALLOWED_ORIGINS` | `https://pelex.tech,https://www.pelex.tech` |
| `SITE_URL` | `https://pelex.tech` |

### Backend credentials

The native runtime will need the existing provider credentials as encrypted Worker secrets (never plain text variables):

- `SUPABASE_SERVICE_KEY` — existing Supabase service-role/service key used by the backend
- `SUPABASE_ANON_KEY` — existing Supabase anon key, if used by a public/auth flow
- `OPENROUTER_API_KEY`
- `GROQ_API_KEY`
- `GEMINI_API_KEY`
- `ANTHROPIC_API_KEY`
- `MISTRAL_API_KEY`
- `NVIDIA_API_KEY`
- `SAMBANOVA_API_KEY`
- `SERPER_API_KEY`
- `LOCKALLY_API_KEY`
- `PAYSTACK_SECRET_KEY`
- `TURNSTILE_SECRET_KEY`
- `SIGNING_SECRET`
- `HOOK_SECRET`
- `EDGE_SECRET` (retain only if the migrated internal hook/auth design uses it; it must not be used as an upstream Render credential)

Set `SUPABASE_URL` as a plain-text variable using the existing Supabase project URL. Do not create a new Supabase project, rotate keys, run migrations, or change database tables for this migration.

Optional provider endpoint/model settings should be copied from the existing backend environment only when those providers are enabled. Never commit any credential value to GitHub or send it in chat.

## What must not be configured

- Do not set `ORIGIN_URL` to `pelex.tech`, the Worker URL, or any other URL pointing back to this Worker.
- Do not configure a Render URL; Render is retired for this deployment.
- Do not change the frontend API URL until the native Worker routes have passed tests.
- Do not remove existing Worker secrets until the new runtime is deployed and verified.

## Required verification before production switch

Test the existing API contract on the Worker:

- `GET /health`
- `GET /commands`
- `POST /auth/guest`
- `POST /chat`
- `POST /chat/stream`
- `POST /voice/stt`
- `GET /media/download`
- Existing payment and account webhooks
- Supabase memory reads/writes and user isolation
- Business, Pitch and Mailbot workflows
- Media upload/download and scheduled/background work

A successful Worker deployment alone does not prove these functions work. Switch the frontend only after route-level tests pass.
