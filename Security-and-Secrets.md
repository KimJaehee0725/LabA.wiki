# Security and Secrets

## Where Secrets Belong

Use server-only files:

- `/opt/lab-stack/env/*.env`
- `/opt/lab-stack/secrets/*`

Never commit real `.env` files, generated OAuth client secrets, access keys,
private keys, SMTP credentials, activation URLs, tokens, session cookies, or
presigned URLs.

## Known Rotation Items

The following were exposed during operational chat and must be treated as
compromised even if no misuse is known:

- GitHub token: revoke and create a new token if still needed.
- Sudo password: rotate on the host.

Do not record replacement values in GitHub or reports.

## Secret Scan Commands

Use these before marking a branch ready:

```bash
rg -n \
  'ghp_|github_pat_|-----BEGIN [A-Z ]*PRIVATE KEY-----|AKIA[0-9A-Z]{16}|client_secret[=:][^<[:space:]]+|password[=:][^<[:space:]]+|token[=:][^<[:space:]]+' \
  .

git diff --check
```

False positives in scripts or documentation are acceptable only when they are
patterns or placeholder examples, not real values.

## Browser Evidence Rules

Evidence may include:

- Timestamp
- Operator initials
- Role being tested
- URL or route
- Pass/fail result
- Private evidence filename

Evidence must not include:

- Passwords
- TOTP seeds
- Session cookies
- Authorization codes
- OAuth access/refresh/ID tokens
- Client secrets
- Private research data

