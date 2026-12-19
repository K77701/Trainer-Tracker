# Release checklist

Copy into the release PR or `notes/release-<version>.md` and tick each line.

## Before
- [ ] All CI checks green on the exact commit being released
- [ ] Deployed to staging with the same image tag; smoke tests passed there
- [ ] Migrations reviewed by a human; backward compatible with the running version (expand/contract); tested on staging with realistic data
- [ ] Production `.env` has every new setting (compare with `.env.example`)
- [ ] HTTPS valid and not expiring within 14 days
- [ ] Last nightly backup succeeded; fresh backup taken now and non-empty
- [ ] Monitoring and alerts are on; error tracking shows the new release name
- [ ] Rollback plan written: previous image tag is `______`
- [ ] People who need to know have been told (time, expected impact)
- [ ] Flutter: app version supports the new API; old app versions still work

## During
- [ ] Pull image -> run migrations -> restart services gracefully
- [ ] `/health/ready` OK
- [ ] Smoke test: login, one key read, one key write, (chat/websocket connects if used)

## After (watch 15-60 min)
- [ ] Error rate and p95 latency normal compared with before the release
- [ ] No new errors in Sentry for this release
- [ ] Disk, CPU, memory, DB connections normal
- [ ] Git tag `vX.Y.Z` pushed; release notes published
- [ ] Any problem -> roll back first, investigate after; write a blameless post-mortem

## Maintenance routine (weekly/monthly)
- [ ] Security updates applied; reboot if needed
- [ ] Disk space and log sizes checked
- [ ] Certificate auto-renew working
- [ ] Monthly restore drill done; time to restore recorded
- [ ] Dependency audit (pip-audit, Flutter packages) reviewed
- [ ] SSH access list reviewed; leavers removed
