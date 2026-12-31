# Claude DNS Maintenance Report

Generated: `2026-12-31T01:58:56Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 179 |
| Pending | 1 |
| Suspect | 2 |
| Quarantine | 22 |
| Excluded | 0 |
| Expired | 43 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 173 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 6 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **179**
Average stability: **96.9%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-backend-frontend.n.anthropic.com` | dead | `2026-12-21T22:44:57Z` | 26 | TLS_ERROR | 34.107.201.223 | 36.6 | 41 |
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 401 | TIMEOUT | 3.13.188.62, 3.139.1.246, 3.19.191.194 | 0.0 | 41 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 78 | TLS_ERROR | 34.98.113.53 | 0.0 | 41 |
| `n-staging.claude.com` | dead | `2026-12-12T07:52:42Z` | 49 | TIMEOUT | 34.162.69.165 | 0.0 | 41 |
| `n.claude.com` | dead | `2026-12-18T01:01:34Z` | 39 | TIMEOUT | 136.79.159.102 | 0.0 | 39 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 90 | TLS_ERROR | 136.68.147.187 | 0.0 | 41 |

## Discovery

Discovery state updated: `2026-12-31T01:58:56Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
