# Claude DNS Maintenance Report

Generated: `2026-12-16T04:33:10Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 172 |
| Pending | 0 |
| Suspect | 8 |
| Quarantine | 33 |
| Excluded | 0 |
| Expired | 21 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 170 |
| Unknown | 0 |
| Suspect | 1 |
| Dead | 3 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **174**
Average stability: **97.1%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 2 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 358 | TIMEOUT | 13.58.45.126, 18.190.140.245, 3.18.247.239 | 0.0 | 22 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 35 | TLS_ERROR | 34.98.113.53 | 0.0 | 22 |
| `metrics.anthropic.com` | alive | `2026-12-16T04:33:10Z` | 1 | TIMEOUT | 136.113.71.169, 34.123.83.248, 35.239.79.203 | 95.5 | 22 |
| `n-staging.claude.com` | suspect | `2026-12-12T07:52:42Z` | 6 | TIMEOUT | 34.162.69.165 | 0.0 | 6 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 47 | TLS_ERROR | 136.68.147.187 | 0.0 | 22 |

## Discovery

Discovery state updated: `2026-12-16T04:33:10Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
