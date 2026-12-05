# Claude DNS Maintenance Report

Generated: `2026-12-05T12:39:43Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 156 |
| Pending | 0 |
| Suspect | 2 |
| Quarantine | 33 |
| Excluded | 0 |
| Expired | 16 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 150 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 6 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **156**
Average stability: **96.0%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 1 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 342 | TIMEOUT | 3.132.8.228, 3.134.232.68, 3.18.41.173 | 0.0 | 27 |
| `hooks.certification-staging.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 19 | TLS_ERROR | 34.149.2.31 | 0.0 | 19 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 19 | TLS_ERROR | 34.98.113.53 | 0.0 | 19 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 31 | TLS_ERROR | 136.68.147.187 | 0.0 | 27 |

## Discovery

Discovery state updated: `2026-12-05T12:39:43Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
