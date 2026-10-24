# pwpush-infra

Compose templates for Password Pusher service.

The pinned 2.16.0 deployment remains anonymous and text-only, with logins and signups disabled. Preserve the existing `DATABASE_URL`, `PWPUSH_MASTER_KEY` and `SECRET_KEY_BASE`. Replacing encryption keys makes existing pushes unreadable.

## Server path

- `/home/ahaly/pwpush`

## Sensitive/runtime files

- `.env` (copy from `.env.example`)

## Bootstrap

```bash
cp .env.example .env
docker compose config --quiet
docker compose up -d
```
