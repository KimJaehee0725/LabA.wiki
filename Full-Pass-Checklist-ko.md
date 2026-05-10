# Full Pass 체크리스트

Full-pass는 relaxed staging flag 없이 실제 DNS, TLS, SMTP, browser OIDC,
role behavior, backup, 최소 운영 evidence가 모두 있다는 뜻입니다.

## 순서

1. 노출된 credential rotate.
2. Secret scan 재실행.
3. Example domain을 실제 DNS로 교체.
4. Trusted TLS certificate 설치.
5. 실제 SMTP 설정 및 테스트.
6. Strict Phase 2 Edge/Auth check 실행.
7. Authentik browser evidence 수집.
8. Strict Huly check와 pilot evidence 수집.
9. Strict MinIO/HF UI check 실행.
10. MinIO/HF role-based browser evidence 수집.
11. Backup, restore, cert expiry, disk usage, uptime alert evidence 완료.
12. 모든 blocker가 해결된 뒤에만 phase report를 conditional-pass에서 pass로 변경.

## Strict Check 원칙

Full-pass에서는 다음을 사용하지 않습니다.

```bash
PHASE2_REQUIRE_REAL_DOMAINS=false
PHASE2_REQUIRE_SMTP=false
PHASE4_REQUIRE_REAL_DOMAINS=false
PHASE5_REQUIRE_REAL_DOMAINS=false
HF_UI_ALLOW_STAGING_BYPASS=true
```

Overleaf full-pass에는 다음도 필요합니다.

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
