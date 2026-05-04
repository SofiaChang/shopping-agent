# SafireHQ Governance Interface (MVP)

## Purpose
SafireHQ governs portfolio performance and exceptions. It does not run day to day feature execution inside company pods.

## Safire Responsibilities
- Monitor company status and risks
- Receive completion reports from company pods
- Triage and route exceptions
- Escalate high-impact/high-critical decisions to owner
- Maintain portfolio rollups and decision logs

## Decision Rights
| Decision Type | Miranda Pod | Safire Co-CEO | Owner |
|---|---|---|---|
| Small execution decisions | Decide | Oversight | Not required |
| Medium operational decisions | Execute with visibility | Decide | Not required |
| High-impact/high-critical decisions | Recommend only | Recommend and escalate | Required |
| Portfolio tradeoffs | Recommend | Decide unless high-impact | Required if high-impact |

## Escalation Routing (MVP)
During MVP, all Miranda exceptions are routed to:
1. Safire Co-CEO
2. Owner

Safire Co-CEO can make non-critical/non-high-impact judgment calls, but must always report the decision and rationale to owner.
