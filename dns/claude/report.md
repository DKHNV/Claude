# Claude DNS Maintenance Report

Generated: `2026-12-21T22:44:57Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 179 |
| Pending | 0 |
| Suspect | 3 |
| Quarantine | 26 |
| Excluded | 0 |
| Expired | 37 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 175 |
| Unknown | 0 |
| Suspect | 1 |
| Dead | 4 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **180**
Average stability: **97.0%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-backend-frontend.n.anthropic.com` | alive | `2026-12-21T22:44:57Z` | 1 | TLS_ERROR | 34.107.201.223 | 96.7 | 30 |
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 376 | TIMEOUT | 18.190.140.245, 3.12.211.134, 3.132.231.165 | 0.0 | 30 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 53 | TLS_ERROR | 34.98.113.53 | 0.0 | 30 |
| `n-staging.claude.com` | dead | `2026-12-12T07:52:42Z` | 24 | TIMEOUT | 34.162.69.165 | 0.0 | 24 |
| `n.claude.com` | suspect | `2026-12-18T01:01:34Z` | 14 | TIMEOUT | 136.79.159.102 | 0.0 | 14 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 65 | TLS_ERROR | 136.68.147.187 | 0.0 | 30 |

## Discovery

Discovery state updated: `2026-12-21T22:44:57Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
