# LabA 자체 호스팅 연구실 플랫폼

English version: [[LabA Self-Hosted Lab Platform|Home]]

이 Wiki는 LabA 자체 호스팅 연구실 플랫폼을 운영자가 빠르게 파악할 수
있도록 만든 관리 문서입니다. 무엇이 실행 중인지, 어떤 점검이 중요한지,
문제가 생겼을 때 어디를 먼저 봐야 하는지를 요약합니다.

## 현재 상태

2026-05-10 기준 활성 구현 경로는 staging 호스트의 `/opt/lab-stack`입니다.

| 영역 | 상태 | 메모 |
| --- | --- | --- |
| Phase 2 Edge/Auth | Conditional-pass | Nginx와 Authentik staging 점검 통과. 실제 DNS/TLS/SMTP는 아직 필요. |
| Phase 3 Huly | Conditional-pass | Huly 핵심 서비스 staging smoke 통과. 브라우저 OIDC와 외부 연동은 남아 있음. |
| Phase 4 MinIO | Conditional-pass | 공유 MinIO bucket/policy, public/private 동작, backup smoke 통과. |
| Phase 5 HF UI | Conditional-pass | Catalog, preview, download, upload, CORS staging smoke 통과. |
| Phase 6 Overleaf | Prepared | 별도 branch/worktree 존재. staging runtime 검증은 아직 pending. |

주 작업 브랜치는 `huly/workspace-mvp`입니다. Phase 6 Overleaf는
`huly/overleaf-mvp`로 분리되어 있어 Phase 2-5 full-pass 준비와 독립적으로
검증할 수 있습니다.

## 먼저 볼 문서

- [[관리자 빠른 시작|Admin-Quickstart-ko]]
- [[아키텍처 개요|Architecture-Overview-ko]]
- [[단계별 상태|Phase-Status-ko]]
- [[보안과 비밀값|Security-and-Secrets-ko]]
- [[운영과 점검|Operations-and-Checks-ko]]
- [[Huly 운영|Huly-Operations-ko]]
- [[스토리지와 HF UI|Storage-and-HF-UI-ko]]
- [[Overleaf Phase 6|Overleaf-Phase-6-ko]]
- [[Full Pass 체크리스트|Full-Pass-Checklist-ko]]
- [[장애 대응과 백업|Incident-and-Backup-ko]]

## 운영 원칙

- 실제 secret은 `/opt/lab-stack/env` 또는 `/opt/lab-stack/secrets`에만 둡니다.
- password, OAuth client secret, private key, activation URL, presigned URL query,
  session cookie, access token은 GitHub, report, chat, screenshot에 남기지 않습니다.
- 현재 staging report는 실제 DNS, trusted TLS, SMTP, browser evidence가 끝나기
  전까지 conditional-pass로 취급합니다.
- 파괴적인 작업은 data와 log 보존 후에만 진행합니다.
- Nginx route 변경이 실패하면 `nginx -t`로 검증하고, 이전 route 파일을
  복구한 뒤 `nginx`만 재생성합니다.
