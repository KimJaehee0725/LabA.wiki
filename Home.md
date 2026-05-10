# LabA Self-Hosted Lab Platform

한국어 버전: [[LabA 자체 호스팅 연구실 플랫폼|Home-ko]]

This wiki is the operator-facing map for the LabA self-hosted research platform.
It summarizes what is running, which checks matter, and where an administrator
should look first.

## Current State

As of 2026-05-10, the active implementation path is `/opt/lab-stack` on the
staging host.

| Area | Status | Notes |
| --- | --- | --- |
| Phase 2 Edge/Auth | Conditional-pass | Nginx and Authentik pass staging checks; real DNS/TLS/SMTP remain pending. |
| Phase 3 Huly | Conditional-pass | Core Huly services pass staging smoke; browser OIDC and external integrations remain pending. |
| Phase 4 MinIO | Conditional-pass | Shared MinIO buckets, policies, public/private behavior, and backup smoke pass staging checks. |
| Phase 5 HF UI | Conditional-pass | Catalog, preview, download, upload, and CORS staging smoke pass. |
| Phase 6 Overleaf | Prepared | Separate branch/worktree exists; staging runtime validation is pending. |

The main working branch is `huly/workspace-mvp`. Phase 6 Overleaf is being kept
separate on `huly/overleaf-mvp` so it can be validated without disturbing the
Phase 2-5 full-pass path.

## Start Here

- [[Admin Quickstart]]
- [[Architecture Overview]]
- [[Phase Status]]
- [[Security and Secrets]]
- [[Operations and Checks]]
- [[Huly Operations]]
- [[Storage and HF UI]]
- [[Overleaf Phase 6]]
- [[Full Pass Checklist]]
- [[Incident and Backup]]

## Operator Rules

- Keep real secrets only under `/opt/lab-stack/env` or `/opt/lab-stack/secrets`.
- Never paste passwords, OAuth client secrets, private keys, activation URLs,
  presigned URL query strings, session cookies, or access tokens into GitHub,
  reports, chat, or screenshots.
- Treat current staging reports as conditional-pass until real DNS, trusted TLS,
  SMTP, and browser evidence are complete.
- Run destructive actions only after preserving data and logs.
- If a route-level Nginx change fails, validate with `nginx -t`, restore the
  previous route file, and recreate only `nginx`.
