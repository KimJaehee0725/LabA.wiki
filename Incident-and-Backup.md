# Incident and Backup

## First Response

1. Stop making changes.
2. Preserve logs and data.
3. Identify whether the problem is route-level, app-level, data-level, or
   credential-level.
4. Do not rotate or overwrite secrets during initial triage unless a credential
   leak is confirmed.
5. Record commands, timestamps, and results without secret values.

## Useful Log Commands

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker logs --tail=200 nginx
docker logs --tail=200 authentik-server
docker logs --tail=200 hf-ui
docker logs --tail=200 minio
```

For Huly or Overleaf, inspect the specific failing container rather than
restarting the whole stack first.

## Backup Coverage

| Area | Backup target |
| --- | --- |
| Postgres | Authentik and other Postgres-backed services |
| MinIO | Shared storage buckets |
| Huly | App data and service-specific storage |
| HF UI | Catalog source and MinIO objects |
| Overleaf | MongoDB, Redis, and `/opt/lab-stack/data/overleaf` |
| Nginx/certs | Config metadata and certificate material |

## Overleaf Backup

After Phase 6 deployment:

```bash
/opt/lab-stack/scripts/95-backup-overleaf.sh
```

Use dry-run first when validating paths:

```bash
DRY_RUN=true /opt/lab-stack/scripts/95-backup-overleaf.sh
```

## Recovery Rule

Restore one service at a time. Validate the recovered service before restarting
dependent services or reloading Nginx.

