# Claude DNS Maintenance Report

Generated: `2026-12-10T18:57:58Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 171 |
| Pending | 6 |
| Suspect | 0 |
| Quarantine | 35 |
| Excluded | 0 |
| Expired | 19 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 167 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 4 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **171**
Average stability: **97.7%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 1 |
| TLS_ERROR | 3 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 351 | TIMEOUT | 13.184.209.166, 13.58.45.126, 3.18.247.239 | 0.0 | 24 |
| `hooks.certification-staging.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 28 | TLS_ERROR | 34.149.2.31 | 0.0 | 24 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 28 | TLS_ERROR | 34.98.113.53 | 0.0 | 24 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 40 | TLS_ERROR | 136.68.147.187 | 0.0 | 24 |

## Discovery

Discovery state updated: `2026-12-10T18:57:58Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
