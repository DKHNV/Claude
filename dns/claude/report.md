# Claude DNS Maintenance Report

Generated: `2026-12-18T01:01:34Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 176 |
| Pending | 2 |
| Suspect | 3 |
| Quarantine | 33 |
| Excluded | 0 |
| Expired | 26 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 172 |
| Unknown | 1 |
| Suspect | 1 |
| Dead | 3 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **177**
Average stability: **96.7%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 3 |
| TLS_ERROR | 2 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 363 | TIMEOUT | 18.190.140.245, 3.12.211.134, 3.132.231.165 | 0.0 | 25 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 40 | TLS_ERROR | 34.98.113.53 | 0.0 | 25 |
| `n-staging.claude.com` | suspect | `2026-12-12T07:52:42Z` | 11 | TIMEOUT | 34.162.69.165 | 0.0 | 11 |
| `n.claude.com` | unknown | `2026-12-18T01:01:34Z` | 1 | TIMEOUT | 136.79.159.102 | 0.0 | 1 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 52 | TLS_ERROR | 136.68.147.187 | 0.0 | 25 |

## Discovery

Discovery state updated: `2026-12-18T01:01:34Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
