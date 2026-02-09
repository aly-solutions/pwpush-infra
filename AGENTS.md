Guidance for coding agents in this repository.

Scope
- This repository manages Password Pusher deployment at `/home/ahaly/pwpush`.

Rules
- Never commit real app/database secrets.
- Keep `.env` runtime-only and track only `.env.example`.
- Validate with `docker compose config` before deployment.
