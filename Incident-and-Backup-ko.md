# 장애 대응과 백업

## First Response

1. 변경을 멈춥니다.
2. Log와 data를 보존합니다.
3. 문제가 route-level, app-level, data-level, credential-level 중 어디에
   있는지 구분합니다.
4. credential leak이 확인되기 전에는 초기 triage 중 secret을 rotate하거나
   overwrite하지 않습니다.
5. Command, timestamp, result를 기록하되 secret 값은 기록하지 않습니다.

## 유용한 Log Commands

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker logs --tail=200 nginx
docker logs --tail=200 authentik-server
docker logs --tail=200 hf-ui
docker logs --tail=200 minio
```

Huly나 Overleaf 문제는 전체 stack을 먼저 restart하지 말고, 실패한 특정
container부터 확인합니다.

## Backup Coverage

| 영역 | Backup target |
| --- | --- |
| Postgres | Authentik과 Postgres-backed service |
| MinIO | 공유 storage bucket |
| Huly | App data와 service-specific storage |
| HF UI | Catalog source와 MinIO object |
| Overleaf | MongoDB, Redis, `/opt/lab-stack/data/overleaf` |
| Nginx/certs | Config metadata와 certificate material |

## Overleaf Backup

Phase 6 배포 후:

```bash
/opt/lab-stack/scripts/95-backup-overleaf.sh
```

Path 검증 시 dry-run을 먼저 사용합니다.

```bash
DRY_RUN=true /opt/lab-stack/scripts/95-backup-overleaf.sh
```

## Recovery Rule

한 번에 하나의 service만 restore합니다. 복구된 service를 검증한 뒤 dependent
service restart 또는 Nginx reload를 진행합니다.
