# Claude DNS Maintenance Report

Generated: `2026-12-23T01:47:39Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 179 |
| Pending | 0 |
| Suspect | 4 |
| Quarantine | 26 |
| Excluded | 0 |
| Expired | 38 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 177 |
| Unknown | 0 |
| Suspect | 1 |
| Dead | 4 |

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
| `api-backend-frontend.n.anthropic.com` | alive | `2026-12-21T22:44:57Z` | 4 | TLS_ERROR | 34.107.201.223 | 87.1 | 31 |
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 379 | TIMEOUT | 3.12.211.134, 3.132.231.165, 3.21.132.180 | 0.0 | 31 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 56 | TLS_ERROR | 34.98.113.53 | 0.0 | 31 |
| `n-staging.claude.com` | dead | `2026-12-12T07:52:42Z` | 27 | TIMEOUT | 34.162.69.165 | 0.0 | 27 |
| `n.claude.com` | suspect | `2026-12-18T01:01:34Z` | 17 | TIMEOUT | 136.79.159.102 | 0.0 | 17 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 68 | TLS_ERROR | 136.68.147.187 | 0.0 | 31 |

## Discovery

Discovery state updated: `2026-12-23T01:47:39Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
