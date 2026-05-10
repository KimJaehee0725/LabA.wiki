# Admin Quickstart

Use this page when you need to understand or validate the platform quickly.

## Runtime Root

```bash
cd /opt/lab-stack
```

Important paths:

| Path | Purpose |
| --- | --- |
| `/opt/lab-stack/compose` | Docker Compose modules |
| `/opt/lab-stack/env` | Server-only environment files and generated secrets |
| `/opt/lab-stack/nginx` | Shared edge Nginx config |
| `/opt/lab-stack/data` | Persistent app data |
| `/opt/lab-stack/reports` | Staging/full-pass evidence summaries |
| `/opt/lab-stack/secrets` | Server-only secret files such as private keys or OAuth JSON |

## Health Snapshot

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker exec nginx nginx -t
```

Expected public ports:

- `nginx`: host ports `80` and `443`
- application containers: no direct host ports

## Integrated Conditional Check

Current staging uses example domains resolved to localhost and relaxed real
domain/SMTP flags:

```bash
STAGING_IP=127.0.0.1 \
  PHASE2_REQUIRE_REAL_DOMAINS=false \
  PHASE2_REQUIRE_SMTP=false \
  PHASE4_REQUIRE_REAL_DOMAINS=false \
  PHASE5_REQUIRE_REAL_DOMAINS=false \
  LABSTACK_INCLUDE_HULY=true \
  LABSTACK_INCLUDE_MINIO=true \
  LABSTACK_INCLUDE_HF_UI=true \
  /opt/lab-stack/scripts/96-check-all.sh
```

Add `LABSTACK_INCLUDE_OVERLEAF=true` only after Phase 6 has been deployed on the
host.

## Stop Conditions

Stop and inspect before continuing if:

- `nginx -t` fails.
- Any app publishes unexpected host ports.
- A script prints secret values.
- Strict checks fail after real DNS/TLS/SMTP are expected to be configured.
- Browser OIDC redirects to an unexpected domain or callback.

