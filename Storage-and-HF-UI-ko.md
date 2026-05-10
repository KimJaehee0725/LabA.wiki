# 스토리지와 HF UI

## 공유 MinIO

공유 core MinIO는 Phase 4 storage layer입니다.

- `lab-models`
- `lab-datasets`
- `lab-artifacts`
- `lab-public`
- `lab-backups`

Huly 내부 MinIO는 공유 model/dataset storage가 아닙니다.

## Role Model

| Authentik group | MinIO policy |
| --- | --- |
| `lab-admin` | `consoleAdmin` |
| `lab-member` | `lab-storage-member-rw` |
| `lab-collab` | `lab-storage-member-rw` |
| `lab-guest` | Console access 없음 |

## HF UI 기능

HF UI는 다음을 지원합니다.

- Model/dataset catalog.
- File tree.
- Presigned download.
- JSON, JSONL, CSV, Parquet dataset preview.
- Single-file presigned upload.
- 기본 overwrite protection.

## Checks

```bash
/opt/lab-stack/scripts/33-bootstrap-minio-storage.sh

STAGING_IP=127.0.0.1 \
PHASE4_REQUIRE_REAL_DOMAINS=false \
  /opt/lab-stack/scripts/34-check-minio-storage.sh

/opt/lab-stack/scripts/43-bootstrap-hf-ui-storage.sh

STAGING_IP=127.0.0.1 \
PHASE5_REQUIRE_REAL_DOMAINS=false \
  /opt/lab-stack/scripts/44-check-hf-ui.sh
```

## Full-Pass Evidence

- MinIO Console role별 browser OIDC login.
- `lab-member`로 HF UI login.
- `lab-guest`의 HF UI guest behavior.
- Browser upload/download/preview evidence.
- Strict browser validation 시 staging bypass 비활성화.
