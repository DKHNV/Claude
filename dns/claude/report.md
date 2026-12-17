# Claude DNS Maintenance Report

Generated: `2026-12-17T01:56:15Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 173 |
| Pending | 1 |
| Suspect | 3 |
| Quarantine | 36 |
| Excluded | 0 |
| Expired | 23 |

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
Average stability: **97.2%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 2 |
| TLS_ERROR | 2 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 360 | TIMEOUT | 18.190.140.245, 3.12.211.134, 3.18.247.239 | 0.0 | 23 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 37 | TLS_ERROR | 34.98.113.53 | 0.0 | 23 |
| `n-staging.claude.com` | suspect | `2026-12-12T07:52:42Z` | 8 | TIMEOUT | 34.162.69.165 | 0.0 | 8 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 49 | TLS_ERROR | 136.68.147.187 | 0.0 | 23 |

## Discovery

Discovery state updated: `2026-12-17T01:56:15Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
