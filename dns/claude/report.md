# Claude DNS Maintenance Report

Generated: `2026-12-17T20:00:17Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 175 |
| Pending | 1 |
| Suspect | 3 |
| Quarantine | 34 |
| Excluded | 0 |
| Expired | 25 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 172 |
| Unknown | 0 |
| Suspect | 1 |
| Dead | 3 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **176**
Average stability: **97.3%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 2 |
| TLS_ERROR | 2 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 362 | TIMEOUT | 18.190.140.245, 3.12.211.134, 3.132.231.165 | 0.0 | 24 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 39 | TLS_ERROR | 34.98.113.53 | 0.0 | 24 |
| `n-staging.claude.com` | suspect | `2026-12-12T07:52:42Z` | 10 | TIMEOUT | 34.162.69.165 | 0.0 | 10 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 51 | TLS_ERROR | 136.68.147.187 | 0.0 | 24 |

## Discovery

Discovery state updated: `2026-12-17T20:00:17Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
