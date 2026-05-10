# 보안과 비밀값

## Secret 보관 위치

서버 전용 파일만 사용합니다.

- `/opt/lab-stack/env/*.env`
- `/opt/lab-stack/secrets/*`

실제 `.env`, 생성된 OAuth client secret, access key, private key, SMTP
credential, activation URL, token, session cookie, presigned URL은 commit하지
않습니다.

## 반드시 rotate해야 하는 항목

운영 대화 중 노출된 값은 악용 여부와 무관하게 compromised로 취급합니다.

- GitHub token: revoke 후 필요하면 새 token 생성.
- sudo password: host에서 변경.

교체된 값은 GitHub나 report에 기록하지 않습니다.

## Secret Scan Commands

브랜치를 ready로 바꾸기 전에 실행합니다.

```bash
rg -n \
  'ghp_|github_pat_|-----BEGIN [A-Z ]*PRIVATE KEY-----|AKIA[0-9A-Z]{16}|client_secret[=:][^<[:space:]]+|password[=:][^<[:space:]]+|token[=:][^<[:space:]]+' \
  .

git diff --check
```

Script나 문서의 pattern/placeholder 예시는 false positive일 수 있지만, 실제
값이면 안 됩니다.

## Browser Evidence 규칙

기록해도 되는 항목:

- Timestamp
- Operator initials
- Test role
- URL 또는 route
- Pass/fail result
- Private evidence filename

기록하면 안 되는 항목:

- Password
- TOTP seed
- Session cookie
- Authorization code
- OAuth access/refresh/ID token
- Client secret
- Private research data
