# P6 TimerDeadline

**Kind:** Scope \
**Used in patterns:** [Human approval gate](../patterns/human-approval-gate.md) · [Durable wait](../patterns/durable-wait.md)

## Definition

A wall-clock limit on a function, a wait, or the whole workflow.

## Why it exists

A wait with no time limit can last forever. The run never fails and never
finishes, and nobody notices until an audit turns it up. Every runtime we
reviewed has native timers (unlike `P10 Budget`), so a missing deadline is a
design mistake rather than a hard problem.

## Inputs

- What it limits: a function, a wait, or the whole workflow.
- The limit: a duration or a point in time.

## Outputs

- One *expired* event, if the limit is reached before the limited thing ends.
- Nothing, if the limited thing ends first.

## Behavior

- The timer survives process restarts. A restart does not reset it.
- It fires at most once.
- It only reports that the limit was reached. What happens next is decided
  where the timer is used.

## Connects to

| Connection point | Primitive | What goes there |
| --- | --- | --- |
| Pending timer | [P9 StateCommit](p09-state-commit.md) | The timer, stored with the parked run |
| After expiry | [P8 Escalation](p08-escalation.md) or [P11 OutcomeContract](p11-outcome-contract.md) | Where an expired run goes |

`P10 Budget` also has a wall-clock dimension. That one limits how long an
agent works. `P6` limits everything else, including time spent waiting on a
person.

## Implementation approaches (illustrative, not requirements)

| Runtime | Construct | Notes |
| --- | --- | --- |
| BPMN 2.0 | Timer boundary event | |
| n8n | Wait node | |
| AWS Step Functions | Wait state / `TimeoutSeconds` | Callback tasks also accept a heartbeat timeout |
| Temporal | Durable timer | Race it against a signal with a selector |
| LangGraph | No first-class primitive | Built around the graph by the application |
