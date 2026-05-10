# Storage and HF UI

## Shared MinIO

Shared core MinIO is the Phase 4 storage layer for:

- `lab-models`
- `lab-datasets`
- `lab-artifacts`
- `lab-public`
- `lab-backups`

Huly's internal MinIO is not part of shared model/dataset storage.

## Role Model

| Authentik group | MinIO policy |
| --- | --- |
| `lab-admin` | `consoleAdmin` |
| `lab-member` | `lab-storage-member-rw` |
| `lab-collab` | `lab-storage-member-rw` |
| `lab-guest` | No Console access |

## HF UI Capabilities

HF UI supports:

- Model and dataset catalog.
- File tree.
- Presigned downloads.
- Dataset preview for JSON, JSONL, CSV, and Parquet.
- Single-file presigned upload.
- Default overwrite protection.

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

## Full-Pass Evidence Needed

- Browser OIDC login for MinIO Console roles.
- HF UI login as `lab-member`.
- HF UI guest behavior as `lab-guest`.
- Browser upload/download/preview evidence.
- Staging bypass disabled for strict browser validation.

