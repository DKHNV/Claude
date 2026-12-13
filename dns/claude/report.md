# Claude DNS Maintenance Report

Generated: `2026-12-13T01:36:27Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 173 |
| Pending | 2 |
| Suspect | 7 |
| Quarantine | 32 |
| Excluded | 0 |
| Expired | 20 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 169 |
| Unknown | 1 |
| Suspect | 0 |
| Dead | 4 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **174**
Average stability: **97.1%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 2 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 354 | TIMEOUT | 13.184.209.166, 13.58.45.126, 3.18.247.239 | 0.0 | 22 |
| `hooks.certification-staging.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 31 | TLS_ERROR | 34.149.2.31 | 0.0 | 22 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 31 | TLS_ERROR | 34.98.113.53 | 0.0 | 22 |
| `n-staging.claude.com` | unknown | `2026-12-12T07:52:42Z` | 2 | TIMEOUT | 34.162.69.165 | 0.0 | 2 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 43 | TLS_ERROR | 136.68.147.187 | 0.0 | 22 |

## Discovery

Discovery state updated: `2026-12-13T01:36:27Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
