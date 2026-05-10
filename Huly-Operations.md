# Huly Operations

## Current State

Huly core services pass staging runtime smoke. Full-pass is pending browser OIDC,
manual workspace evidence, GitHub App credentials, Google Calendar credentials,
Notion import evidence, and one-week pilot usage.

## Runtime Checks

```bash
PHASE3_REQUIRE_REAL_DOMAINS=false \
PHASE3_REQUIRE_GITHUB=false \
PHASE3_REQUIRE_CALENDAR=false \
  /opt/lab-stack/scripts/23-check-phase3-huly-preflight.sh

STAGING_IP=127.0.0.1 /opt/lab-stack/scripts/30-check-huly.sh
PHASE3_REQUIRE_PILOT_FULL_PASS=false /opt/lab-stack/scripts/32-check-huly-pilot.sh
```

## Manual Evidence Needed

- Member browser OIDC login.
- Second pilot user login.
- Workspace visibility for both users.
- Seeded channels, projects, docs, and issues.
- Logout and fresh-private-browser login requirement.
- GitHub issue/PR roundtrip after credentials exist.
- Google Calendar OAuth and event sync after credentials exist.
- Notion sample scrub/import.
- One-week pilot table.

## Integration Credentials

Store only on the server:

- GitHub App private key and webhook/client secrets.
- Google Calendar OAuth JSON.

Preferred paths:

- `/opt/lab-stack/secrets/huly/`
- `/opt/lab-stack/env/30-huly.env`

