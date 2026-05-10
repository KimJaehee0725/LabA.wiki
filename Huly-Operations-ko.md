# Huly 운영

## 현재 상태

Huly 핵심 서비스는 staging runtime smoke를 통과했습니다. Full-pass에는
browser OIDC, 수동 workspace evidence, GitHub App credential, Google Calendar
credential, Notion import evidence, 1주 pilot usage가 필요합니다.

## Runtime Checks

```bash
PHASE3_REQUIRE_REAL_DOMAINS=false \
PHASE3_REQUIRE_GITHUB=false \
PHASE3_REQUIRE_CALENDAR=false \
  /opt/lab-stack/scripts/23-check-phase3-huly-preflight.sh

STAGING_IP=127.0.0.1 /opt/lab-stack/scripts/30-check-huly.sh
PHASE3_REQUIRE_PILOT_FULL_PASS=false /opt/lab-stack/scripts/32-check-huly-pilot.sh
```

## 필요한 수동 Evidence

- Member browser OIDC login.
- 두 번째 pilot user login.
- 두 user가 같은 workspace를 볼 수 있음.
- Seeded channel, project, doc, issue 확인.
- Logout 후 fresh private browser에서 다시 login이 요구됨.
- Credential 준비 후 GitHub issue/PR roundtrip.
- Credential 준비 후 Google Calendar OAuth와 event sync.
- Notion sample scrub/import.
- 1주 pilot table.

## Integration Credential

서버에만 보관합니다.

- GitHub App private key, webhook secret, client secret.
- Google Calendar OAuth JSON.

권장 경로:

- `/opt/lab-stack/secrets/huly/`
- `/opt/lab-stack/env/30-huly.env`
