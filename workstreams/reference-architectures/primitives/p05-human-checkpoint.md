# P5 HumanCheckpoint

**Kind:** Node \
**Used in patterns:** [Human approval gate](../patterns/human-approval-gate.md) · [Proposal/execution split](../patterns/proposal-execution-split.md)

## Definition

A point where the workflow pauses, durably, until a person makes a decision.

## Why it exists

If the pause has no name in the workflow, "human in the loop" turns into a
side channel. It can't be resumed or audited, and from the outside it looks
the same as a stalled run. When a human decision is required, only a pause
that lives in the workflow's own state can show it happened. Which actions
need one under a given regulation is for the Governance, Risk & Regulatory
Alignment WG to say.

## Inputs

- The subject of the decision: the exact item the person is asked to decide on.
- Who may decide: a person or a group of people.
- The decisions the person may choose from.

## Outputs

- One decision from the allowed set.
- The identity of the person who made it, and when.
- Optional feedback from that person.

## Behavior

- The run stays paused until a decision arrives. The pause survives process
  restarts.
- Only an explicit decision from an allowed person ends the pause. Silence and
  delivery failure are not decisions.
- The decision applies to the subject that was shown, and to nothing else.
- The same decision delivered twice counts once.

## Connects to

| Connection point | Primitive | What goes there |
| --- | --- | --- |
| Time limit | [P6 TimerDeadline](p06-timer-deadline.md) | How long the pause may last |
| No decision, or "not mine to decide" | [P8 Escalation](p08-escalation.md) | Who gets the decision next |
| Parked run | [P9 StateCommit](p09-state-commit.md) | The paused run and the decision |
| Decision evidence | [P12 AuditRecord](p12-audit-record.md) | Who decided, on what, and when |

## Implementation approaches (illustrative, not requirements)

| Runtime | Construct | Notes |
| --- | --- | --- |
| BPMN 2.0 | User task + gateway | Engines such as Camunda support assignees and candidate groups |
| n8n | `sendAndWait` operation | |
| AWS Step Functions | `.waitForTaskToken` | The task token has to be protected and correlated |
| Temporal | Signal | |
| LangGraph | `interrupt()` | Waits indefinitely unless the application adds a timeout |

Each of these can host the pause. None of them alone checks who decided, ties
the decision to the subject that was shown, or drops duplicate events.

## Open questions

- Policy authorization (a versioned rule set deciding instead of a person) has
  no primitive. Is it a variant of `P5`, or does it need its own?
- The [core workflow terms](../../taxonomy/terms.md) define *Human-in-the-Loop*
  as a pattern and a Handoff subtype. How does `P5` relate to that term?
