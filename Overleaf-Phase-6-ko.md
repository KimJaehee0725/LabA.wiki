# Overleaf Phase 6

## 현재 상태

Overleaf는 Phase 2-5 full-pass 경로와 의도적으로 분리되어 있습니다.

- Branch: `huly/overleaf-mvp`
- Worktree: `/workspace/LargeProject/LabA-overleaf`
- Status: implementation prepared, staging runtime validation pending
- Account model: manual accounts only
- SSO: Phase 6 범위 밖

## Runtime Shape

| Component | 용도 |
| --- | --- |
| `overleaf` | Overleaf CE app |
| `overleaf-mongo` | Dedicated MongoDB with single-node replica set |
| `overleaf-redis` | Dedicated Redis with password auth |
| Nginx route | `https://overleaf.lab.example.ac.kr` |

Overleaf container는 host port를 publish하면 안 됩니다.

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

`nginx -t`가 통과한 뒤에만 `nginx`를 recreate합니다.

## Automated Check

```bash
STAGING_IP=127.0.0.1 \
PHASE6_REQUIRE_REAL_DOMAINS=false \
PHASE6_REQUIRE_SMTP=false \
  /opt/lab-stack/scripts/80-check-overleaf.sh
```

## Manual Browser Smoke

관리자가 private하게 확인할 항목:

- Admin activation.
- Login/logout.
- English LaTeX compile.
- Korean `kotex` compile.
- Two-session collaboration behavior.
- Real SMTP 준비 후 invite/password flow.

Admin activation URL은 GitHub에 기록하지 않습니다.
