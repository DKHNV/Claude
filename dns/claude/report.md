# Claude DNS Maintenance Report

Generated: `2026-12-25T11:08:36Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 179 |
| Pending | 1 |
| Suspect | 4 |
| Quarantine | 24 |
| Excluded | 0 |
| Expired | 39 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 176 |
| Unknown | 0 |
| Suspect | 1 |
| Dead | 5 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **182**
Average stability: **97.0%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-backend-frontend.n.anthropic.com` | suspect | `2026-12-21T22:44:57Z` | 11 | TLS_ERROR | 34.107.201.223 | 68.6 | 35 |
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 386 | TIMEOUT | 3.139.1.246, 3.19.191.194, 3.21.132.180 | 0.0 | 35 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 63 | TLS_ERROR | 34.98.113.53 | 0.0 | 35 |
| `n-staging.claude.com` | dead | `2026-12-12T07:52:42Z` | 34 | TIMEOUT | 34.162.69.165 | 0.0 | 34 |
| `n.claude.com` | dead | `2026-12-18T01:01:34Z` | 24 | TIMEOUT | 136.79.159.102 | 0.0 | 24 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 75 | TLS_ERROR | 136.68.147.187 | 0.0 | 35 |

## Discovery

Discovery state updated: `2026-12-25T11:08:36Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
