# Claude DNS Maintenance Report

Generated: `2026-12-20T00:06:14Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 179 |
| Pending | 2 |
| Suspect | 2 |
| Quarantine | 31 |
| Excluded | 0 |
| Expired | 31 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 175 |
| Unknown | 1 |
| Suspect | 0 |
| Dead | 4 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **180**
Average stability: **96.9%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| NETWORK_ERROR | 1 |
| TIMEOUT | 3 |
| TLS_ERROR | 1 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `atlantis-sandbox.c.anthropic.com` | dead | `2026-08-20T17:28:27Z` | 370 | TIMEOUT | 18.190.140.245, 3.12.211.134, 3.132.231.165 | 0.0 | 27 |
| `hooks.certification.anthropic.com` | dead | `2026-11-25T00:08:46Z` | 47 | NETWORK_ERROR | 34.98.113.53 | 0.0 | 27 |
| `n-staging.claude.com` | dead | `2026-12-12T07:52:42Z` | 18 | TIMEOUT | 34.162.69.165 | 0.0 | 18 |
| `n.claude.com` | unknown | `2026-12-18T01:01:34Z` | 8 | TIMEOUT | 136.79.159.102 | 0.0 | 8 |
| `operator.certification.anthropic.com` | dead | `2026-11-19T22:46:35Z` | 59 | TLS_ERROR | 136.68.147.187 | 0.0 | 27 |

## Discovery

Discovery state updated: `2026-12-20T00:06:14Z`

## Notes

- Public active DNS file: `Claude_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
