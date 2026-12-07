# Claude DNS Maintenance Report

Generated: `2026-12-07T14:16:21Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 158 |
| Pending | 1 |
| Suspect | 4 |
| Quarantine | 31 |
| Excluded | 0 |
| Expired | 18 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 154 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 6 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **160**
Average stability: **96.2%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 1 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 346 | TIMEOUT | 13.184.209.166, 3.132.8.228, 3.18.41.173 | 0.0 | 25 |
| `hooks.certification-staging.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 23 | TLS_ERROR | 34.149.2.31 | 0.0 | 23 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 23 | TLS_ERROR | 34.98.113.53 | 0.0 | 23 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 35 | TLS_ERROR | 136.68.147.187 | 0.0 | 25 |

## Discovery

Discovery state updated: `2026-12-07T14:16:21Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
