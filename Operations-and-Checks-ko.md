# 운영과 점검

## 기본 점검 순서

아래에서 위로 점검합니다.

1. Core Postgres/Redis.
2. Nginx edge.
3. Authentik.
4. Huly.
5. MinIO.
6. HF UI.
7. Overleaf. Phase 6 배포 후에만 포함.

## 주요 Script

| Script | 용도 |
| --- | --- |
| `04-check-core.sh` | Core Postgres/Redis health. |
| `10-check-edge.sh` | Nginx config/network check. |
| `19-check-phase2-preflight.sh` | Strict 또는 relaxed Edge/Auth preflight. |
| `20-check-authentik.sh` | Authentik reachability와 group check. |
| `30-check-huly.sh` | Huly runtime smoke. |
| `34-check-minio-storage.sh` | 공유 MinIO bucket/policy/API check. |
| `44-check-hf-ui.sh` | HF UI catalog/preview/upload check. |
| `80-check-overleaf.sh` | Phase 6 배포 후 Overleaf runtime smoke. |
| `96-check-all.sh` | Optional module 포함 통합 check. |

## Staging Flags

현재 staging 환경에서만 relaxed flag를 사용합니다.

```bash
PHASE2_REQUIRE_REAL_DOMAINS=false
PHASE2_REQUIRE_SMTP=false
PHASE4_REQUIRE_REAL_DOMAINS=false
PHASE5_REQUIRE_REAL_DOMAINS=false
PHASE6_REQUIRE_REAL_DOMAINS=false
PHASE6_REQUIRE_SMTP=false
```

Full-pass에서는 relaxed flag를 제거하고 실제 DNS/TLS/SMTP를 사용해야 합니다.

## Nginx Safety

Edge reload 또는 recreate 전에는 반드시 확인합니다.

```bash
docker exec nginx nginx -t
```

실패하면 `nginx`를 재생성하지 않습니다. 이전 route 파일을 복구하고 다시
`nginx -t`를 실행합니다.
