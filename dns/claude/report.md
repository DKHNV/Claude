# Claude DNS Maintenance Report

Generated: `2027-01-01T21:50:42Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 180 |
| Pending | 1 |
| Suspect | 1 |
| Quarantine | 22 |
| Excluded | 0 |
| Expired | 44 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 174 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 6 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **180**
Average stability: **96.8%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `api-backend-frontend.n.anthropic.com` | dead | `2026-12-21T22:44:57Z` | 31 | TLS_ERROR | 34.107.201.223 | 24.4 | 41 |
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 406 | TIMEOUT | 3.13.188.62, 3.139.1.246, 3.140.171.72 | 0.0 | 41 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 83 | TLS_ERROR | 34.98.113.53 | 0.0 | 41 |
| `n-staging.claude.com` | dead | `2026-12-12T07:52:42Z` | 54 | TIMEOUT | 34.162.69.165 | 0.0 | 41 |
| `n.claude.com` | dead | `2026-12-18T01:01:34Z` | 44 | TIMEOUT | 136.79.159.102 | 0.0 | 41 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 95 | TLS_ERROR | 136.68.147.187 | 0.0 | 41 |

## Discovery

Discovery state updated: `2027-01-01T21:50:42Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
