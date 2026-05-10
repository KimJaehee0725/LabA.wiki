# Overleaf Phase 6

## Current State

Overleaf is intentionally separated from the Phase 2-5 full-pass path.

- Branch: `huly/overleaf-mvp`
- Worktree: `/workspace/LargeProject/LabA-overleaf`
- Status: implementation prepared, staging runtime validation pending
- Account model: manual accounts only
- SSO: out of scope for Phase 6

## Runtime Shape

| Component | Purpose |
| --- | --- |
| `overleaf` | Overleaf CE app |
| `overleaf-mongo` | Dedicated MongoDB with single-node replica set |
| `overleaf-redis` | Dedicated Redis with password auth |
| Nginx route | `https://overleaf.lab.example.ac.kr` |

No Overleaf container should publish host ports.

## Staging Sequence

```bash
cd /opt/lab-stack/compose/overleaf

docker compose \
  --env-file /opt/lab-stack/env/00-global.env \
  --env-file /opt/lab-stack/env/70-overleaf.env \
  build

docker compose \
  --env-file /opt/lab-stack/env/00-global.env \
  --env-file /opt/lab-stack/env/70-overleaf.env \
  up -d overleaf-mongo overleaf-redis

/opt/lab-stack/scripts/81-bootstrap-overleaf.sh

docker compose \
  --env-file /opt/lab-stack/env/00-global.env \
  --env-file /opt/lab-stack/env/70-overleaf.env \
  up -d overleaf

docker exec nginx nginx -t
```

Only recreate `nginx` after the config test passes.

## Automated Check

```bash
STAGING_IP=127.0.0.1 \
PHASE6_REQUIRE_REAL_DOMAINS=false \
PHASE6_REQUIRE_SMTP=false \
  /opt/lab-stack/scripts/80-check-overleaf.sh
```

## Manual Browser Smoke

The administrator should privately verify:

- Admin activation.
- Login/logout.
- English LaTeX compile.
- Korean `kotex` compile.
- Two-session collaboration behavior.
- SMTP invite/password flow after real SMTP exists.

Never record the admin activation URL in GitHub.

