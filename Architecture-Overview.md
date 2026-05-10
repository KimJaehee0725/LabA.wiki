# Architecture Overview

## High-Level Shape

LabA is a Docker Compose based self-hosted lab platform. The shared edge is
Nginx, identity is Authentik, and active services use `/opt/lab-stack` as the
runtime root.

```text
Internet / operator browser
        |
      Nginx
        |
  labstack_backend network
        |
  Authentik, Huly, HF UI, Overleaf
        |
  labstack_data network
        |
  Postgres, Redis, MinIO, app-owned databases
```

## Active Components

| Component | Role | Notes |
| --- | --- | --- |
| Nginx | Only public HTTP/S entrypoint | Loads active route files from `/opt/lab-stack/nginx/conf.d`. |
| Authentik | Identity provider | Groups: `lab-admin`, `lab-member`, `lab-collab`, `lab-guest`. |
| Huly | Workspace MVP | Uses app-native OIDC; GitHub and Calendar integrations are pending real credentials. |
| MinIO | Shared storage | Stores models, datasets, artifacts, public downloads, and backups. |
| HF UI | Model/dataset catalog | Reads/writes selected MinIO prefixes through service credentials. |
| Overleaf | Paper collaboration | Phase 6, manual accounts only, no Authentik SSO in this phase. |

## Storage Split

- Shared core MinIO is the Phase 4 storage layer.
- Huly's internal `huly-minio` is Huly-only and should not be reused for lab
  model/dataset storage.
- Overleaf uses its own MongoDB and Redis, plus `/opt/lab-stack/data/overleaf`.

## Domain Pattern

Current staging still uses example domains:

| Service | Domain |
| --- | --- |
| Authentik | `auth.lab.example.ac.kr` |
| Huly | `huly.lab.example.ac.kr` |
| MinIO Console | `files.lab.example.ac.kr` |
| S3 API | `s3.lab.example.ac.kr` |
| HF UI | `hf.lab.example.ac.kr` |
| Overleaf | `overleaf.lab.example.ac.kr` |

Full-pass requires real DNS and trusted TLS for these domains.

