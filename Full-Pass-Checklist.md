# Full Pass Checklist

Full-pass means no relaxed staging flags and evidence exists for real DNS, TLS,
SMTP, browser OIDC, role behavior, backups, and minimal operations.

## Order

1. Rotate exposed credentials.
2. Rerun secret scans.
3. Replace example domains with real DNS.
4. Install trusted TLS certificates.
5. Configure and test real SMTP.
6. Run strict Phase 2 Edge/Auth checks.
7. Capture Authentik browser evidence.
8. Run strict Huly checks and collect pilot evidence.
9. Run strict MinIO and HF UI checks.
10. Capture MinIO/HF role-based browser evidence.
11. Complete backup, restore, cert expiry, disk usage, and uptime alert evidence.
12. Update phase reports from conditional-pass to pass only after every blocker is resolved.

## Strict Check Principle

Do not use these in full-pass:

```bash
PHASE2_REQUIRE_REAL_DOMAINS=false
PHASE2_REQUIRE_SMTP=false
PHASE4_REQUIRE_REAL_DOMAINS=false
PHASE5_REQUIRE_REAL_DOMAINS=false
HF_UI_ALLOW_STAGING_BYPASS=true
```

Overleaf full-pass also requires:

```bash
PHASE6_REQUIRE_SMTP=true
```

## Evidence Template

| Check | Timestamp | Role | Result | Evidence ref | Notes |
| --- | --- | --- | --- | --- | --- |
| DNS/TLS | | | | | |
| SMTP | | | | | |
| Authentik login/MFA | | | | | |
| Huly OIDC | | | | | |
| MinIO role | | | | | |
| HF UI upload/preview | | | | | |
| Backup/restore | | | | | |

