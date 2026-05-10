# Operations and Checks

## Core Check Order

Run checks from the bottom of the stack upward:

1. Core Postgres/Redis.
2. Nginx edge.
3. Authentik.
4. Huly.
5. MinIO.
6. HF UI.
7. Overleaf, only after Phase 6 deployment.

## Important Scripts

| Script | Purpose |
| --- | --- |
| `04-check-core.sh` | Core Postgres/Redis health. |
| `10-check-edge.sh` | Nginx config/network check. |
| `19-check-phase2-preflight.sh` | Strict or relaxed Edge/Auth preflight. |
| `20-check-authentik.sh` | Authentik reachability and group check. |
| `30-check-huly.sh` | Huly runtime smoke. |
| `34-check-minio-storage.sh` | Shared MinIO bucket/policy/API check. |
| `44-check-hf-ui.sh` | HF UI catalog/preview/upload check. |
| `80-check-overleaf.sh` | Overleaf runtime smoke after Phase 6 deployment. |
| `96-check-all.sh` | Integrated check with optional modules. |

## Staging Flags

Use relaxed flags only in the current staging environment:

```bash
PHASE2_REQUIRE_REAL_DOMAINS=false
PHASE2_REQUIRE_SMTP=false
PHASE4_REQUIRE_REAL_DOMAINS=false
PHASE5_REQUIRE_REAL_DOMAINS=false
PHASE6_REQUIRE_REAL_DOMAINS=false
PHASE6_REQUIRE_SMTP=false
```

Full-pass must remove relaxed flags and use real DNS/TLS/SMTP.

## Nginx Safety

Before any edge reload or recreate:

```bash
docker exec nginx nginx -t
```

If the test fails, do not recreate `nginx`. Restore the prior route file and run
`nginx -t` again.

