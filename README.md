# pwpush-infra

Compose templates for Password Pusher service.

## Server path

- `/home/ahaly/pwpush`

## Sensitive/runtime files

- `.env` (copy from `.env.example`)

## Bootstrap

```bash
cp .env.example .env
docker compose config
docker compose up -d
```
