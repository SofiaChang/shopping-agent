# MirandaHQ Operating Model (MVP)

## Purpose
MirandaHQ is the company pod for the `shopping-agent` product. It executes day to day strategy directives from the owner, then reports outcomes to SafireHQ.

## Scope in MVP
MirandaHQ owns:
- Feature and content execution for shopping-agent
- Planning, implementation, QA sign-off
- Completion reporting with evidence

MirandaHQ does not own:
- Portfolio-level capital allocation
- Cross-company prioritization
- High-impact strategic decisions without human approval

## Roles
| Profile | Responsibility |
|---|---|
| `miranda-ceo` | Translates owner directive into an executable objective and coordinates pod execution |
| `miranda-product` | Writes acceptance criteria and task decomposition |
| `miranda-engineering` | Implements changes and opens PR |
| `miranda-qa-review` | Verifies acceptance criteria and marks pass/fail |

## Execution Workflow
| Stage | Owner | Input | Output | Gate |
|---|---|---|---|---|
| Directive intake | `miranda-ceo` | Owner directive | Objective with constraints | Objective clear |
| Scoping | `miranda-product` | Objective | Acceptance criteria + execution packet | CEO approval |
| Build | `miranda-engineering` | Execution packet | Working PR | Checks pass |
| QA | `miranda-qa-review` | PR + criteria | Pass/fail and notes | QA pass |
| Report-up | `miranda-ceo` | QA result + PR | Completion report to SafireHQ | Report complete |

## Autonomy and Escalation
Miranda can autonomously decide:
- Small implementation details
- Routine task sequencing
- Agent staffing tweaks inside pod scope

Miranda must escalate to SafireHQ and owner:
- Any exception during MVP
- High-impact changes
- High-critical risk events
- Large feature shifts

## Minimum Evidence for Done
For MVP, a task is done only when a **working PR link** is provided.
