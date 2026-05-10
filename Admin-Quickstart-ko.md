# 관리자 빠른 시작

플랫폼 상태를 빠르게 파악하거나 staging 점검을 실행할 때 보는 문서입니다.

## Runtime Root

```bash
cd /opt/lab-stack
```

주요 경로:

| 경로 | 용도 |
| --- | --- |
| `/opt/lab-stack/compose` | Docker Compose 모듈 |
| `/opt/lab-stack/env` | 서버 전용 env 파일과 생성된 secret |
| `/opt/lab-stack/nginx` | 공유 edge Nginx 설정 |
| `/opt/lab-stack/data` | 영속 app data |
| `/opt/lab-stack/reports` | staging/full-pass 증거 요약 |
| `/opt/lab-stack/secrets` | private key, OAuth JSON 등 서버 전용 secret 파일 |

## Health Snapshot

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker exec nginx nginx -t
```

예상 public port:

- `nginx`: host port `80`, `443`
- application container: direct host port 없음

## 통합 Conditional Check

현재 staging은 example domain을 localhost로 resolve하고, real domain/SMTP
조건을 완화해서 검사합니다.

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

Phase 6 Overleaf를 host에 배포한 뒤에만 `LABSTACK_INCLUDE_OVERLEAF=true`를
추가합니다.

## 중단 조건

다음 상황에서는 계속 진행하지 말고 먼저 원인을 확인합니다.

- `nginx -t` 실패.
- app container가 예상치 못한 host port를 publish함.
- script가 secret 값을 출력함.
- real DNS/TLS/SMTP 설정 후 strict check가 실패함.
- browser OIDC redirect가 예상 domain 또는 callback과 다름.
