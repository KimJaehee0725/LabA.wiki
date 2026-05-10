# 단계별 상태

## Phase 2: Edge/Auth

상태: conditional-pass.

검증됨:

- Nginx config와 80/443 edge route.
- Authentik container와 root config endpoint.
- 필수 Authentik group.
- Huly, MinIO, HF UI용 OIDC provider metadata.

남은 작업:

- 실제 DNS와 trusted TLS.
- 실제 SMTP.
- Admin MFA, invitation-only enrollment, browser evidence.

## Phase 3: Huly

상태: conditional-pass.

검증됨:

- Huly 핵심 서비스가 Nginx 뒤에서 실행됨.
- App container가 direct host port를 publish하지 않음.
- Huly route와 Authentik OIDC discovery가 staging에서 동작.
- 수동 pilot workspace setup용 seed bundle 존재.

남은 작업:

- Browser OIDC login.
- Workspace seed 완료.
- GitHub App roundtrip.
- Google Calendar OAuth/event sync.
- Notion sample scrub/import.
- 1주 pilot evidence.

## Phase 4: MinIO

상태: conditional-pass.

검증됨:

- Bucket이 존재하고 versioning이 활성화됨.
- Private bucket은 anonymous access를 거부함.
- Public bucket은 anonymous download를 지원함.
- Upload/stat/download와 backup smoke 통과.

남은 작업:

- 실제 DNS/TLS.
- Admin/member/guest browser OIDC role evidence.

## Phase 5: HF UI

상태: conditional-pass.

검증됨:

- Model/dataset catalog.
- File tree와 presigned download.
- JSON/JSONL/CSV/Parquet preview.
- Overwrite protection이 있는 presigned upload.
- CORS/direct PUT staging smoke.

남은 작업:

- Browser OIDC evidence.
- Real DNS/TLS 후 staging bypass 없이 strict mode 검증.

## Phase 6: Overleaf

상태: implementation prepared.

로컬에서 검증됨:

- Compose render.
- Shell syntax.
- Bootstrap/backup dry-run.
- `git diff --check`.

남은 작업:

- Staging image build와 runtime check.
- `/opt/lab-stack`에서 Mongo replica initialization.
- Admin activation.
- Browser compile smoke.
- Invite/password flow용 real SMTP.
