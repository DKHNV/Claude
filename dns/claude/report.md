# Claude DNS Maintenance Report

Generated: `2026-12-22T10:50:42Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 178 |
| Pending | 0 |
| Suspect | 5 |
| Quarantine | 27 |
| Excluded | 0 |
| Expired | 37 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 176 |
| Unknown | 0 |
| Suspect | 1 |
| Dead | 4 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **181**
Average stability: **97.0%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-backend-frontend.n.anthropic.com` | alive | `2026-12-21T22:44:57Z` | 2 | TLS_ERROR | 34.107.201.223 | 93.3 | 30 |
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 377 | TIMEOUT | 18.190.140.245, 3.12.211.134, 3.132.231.165 | 0.0 | 30 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 54 | TLS_ERROR | 34.98.113.53 | 0.0 | 30 |
| `n-staging.claude.com` | dead | `2026-12-12T07:52:42Z` | 25 | TIMEOUT | 34.162.69.165 | 0.0 | 25 |
| `n.claude.com` | suspect | `2026-12-18T01:01:34Z` | 15 | TIMEOUT | 136.79.159.102 | 0.0 | 15 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 66 | TLS_ERROR | 136.68.147.187 | 0.0 | 30 |

## Discovery

Discovery state updated: `2026-12-22T10:50:42Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
