# 아키텍처 개요

## 큰 구조

LabA는 Docker Compose 기반 자체 호스팅 연구실 플랫폼입니다. Public HTTP/S
진입점은 Nginx 하나로 제한하고, identity provider는 Authentik을 사용합니다.
활성 runtime root는 `/opt/lab-stack`입니다.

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

## 활성 컴포넌트

| 컴포넌트 | 역할 | 메모 |
| --- | --- | --- |
| Nginx | 유일한 public HTTP/S entrypoint | `/opt/lab-stack/nginx/conf.d`의 active route를 load. |
| Authentik | Identity provider | group: `lab-admin`, `lab-member`, `lab-collab`, `lab-guest`. |
| Huly | Workspace MVP | App-native OIDC 사용. GitHub/Calendar 연동은 real credential pending. |
| MinIO | 공유 storage | model, dataset, artifact, public download, backup 저장. |
| HF UI | Model/dataset catalog | MinIO prefix를 service credential로 읽고 씀. |
| Overleaf | 논문 협업 | Phase 6. 수동 계정만 사용하며 이번 phase에는 Authentik SSO 없음. |

## Storage 분리

- 공유 core MinIO가 Phase 4 storage layer입니다.
- Huly 내부 `huly-minio`는 Huly 전용이며 lab model/dataset storage로 재사용하지 않습니다.
- Overleaf는 자체 MongoDB/Redis와 `/opt/lab-stack/data/overleaf`를 사용합니다.

## Domain Pattern

현재 staging은 example domain을 사용합니다.

| 서비스 | Domain |
| --- | --- |
| Authentik | `auth.lab.example.ac.kr` |
| Huly | `huly.lab.example.ac.kr` |
| MinIO Console | `files.lab.example.ac.kr` |
| S3 API | `s3.lab.example.ac.kr` |
| HF UI | `hf.lab.example.ac.kr` |
| Overleaf | `overleaf.lab.example.ac.kr` |

Full-pass에는 실제 DNS와 trusted TLS가 필요합니다.
