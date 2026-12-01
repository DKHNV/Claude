# Claude DNS Maintenance Report

Generated: `2026-12-01T06:10:23Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 153 |
| Pending | 2 |
| Suspect | 1 |
| Quarantine | 34 |
| Excluded | 0 |
| Expired | 14 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 147 |
| Unknown | 0 |
| Suspect | 2 |
| Dead | 4 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **153**
Average stability: **95.8%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 336 | TIMEOUT | 3.134.232.68, 3.151.85.3, 3.21.153.250 | 0.0 | 30 |
| `atlantis-staging.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 336 | TIMEOUT | 18.119.249.226, 3.128.13.101, 3.133.230.181 | 0.0 | 30 |
| `atlantis.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 336 | TIMEOUT | 18.190.194.172, 3.137.118.49, 3.138.148.190 | 0.0 | 30 |
| `hooks.certification-staging.anthropic.com` | suspect | `2026-11-25T00:08:46Z` | 13 | TLS_ERROR | 34.149.2.31 | 0.0 | 13 |
| `hooks.certification.anthropic.com` | suspect | `2026-11-25T00:08:46Z` | 13 | TLS_ERROR | 34.98.113.53 | 0.0 | 13 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 25 | TLS_ERROR | 136.68.147.187 | 0.0 | 25 |

## Discovery

Discovery state updated: `2026-12-01T06:10:23Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
