# Phase Status

## Phase 2: Edge/Auth

Status: conditional-pass.

Validated:

- Nginx config and 80/443 edge route.
- Authentik containers and root config endpoint.
- Required Authentik groups.
- OIDC provider metadata for Huly, MinIO, and HF UI.

Pending:

- Real DNS and trusted TLS.
- Real SMTP.
- Admin MFA, invitation-only enrollment, and browser evidence.

## Phase 3: Huly

Status: conditional-pass.

Validated:

- Core Huly services are running behind Nginx.
- App containers publish no direct host ports.
- Huly route and Authentik OIDC discovery work in staging.
- Seed bundle exists for manual pilot workspace setup.

Pending:

- Browser OIDC login.
- Workspace seed completion.
- GitHub App roundtrip.
- Google Calendar OAuth/event sync.
- Notion sample scrub/import.
- One-week pilot evidence.

## Phase 4: MinIO

Status: conditional-pass.

Validated:

- Buckets exist and versioning is enabled.
- Private buckets deny anonymous access.
- Public bucket supports anonymous download.
- Upload/stat/download and backup smoke pass.

Pending:

- Real DNS/TLS.
- Browser OIDC role evidence for admin/member/guest.

## Phase 5: HF UI

Status: conditional-pass.

Validated:

- Model/dataset catalog.
- File tree and presigned download.
- JSON/JSONL/CSV/Parquet preview.
- Presigned upload with overwrite protection.
- CORS/direct PUT staging smoke.

Pending:

- Browser OIDC evidence.
- Strict mode without staging bypass after real DNS/TLS.

## Phase 6: Overleaf

Status: implementation prepared.

Validated locally:

- Compose render.
- Shell syntax.
- Bootstrap and backup dry-runs.
- `git diff --check`.

Pending:

- Staging image build and runtime check.
- Mongo replica initialization on `/opt/lab-stack`.
- Admin activation.
- Browser compile smoke.
- Real SMTP for invites/password flows.

