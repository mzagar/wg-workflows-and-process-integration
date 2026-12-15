# Pn PrimitiveName

**Kind:** Node / Scope / Control transfer / Record \
**Used in patterns:** Links to the patterns in `patterns/` that use this primitive

*(Header convention: every field line ends with a trailing backslash except
the last; field values start capitalized.)*

> **What belongs here.** Write a sentence in this file only if it is true of
> this primitive alone. If the sentence needs a second primitive or a problem
> context to make sense, it belongs in a pattern. A primitive is never
> required by itself; a pattern says when it is required.

## Definition

One sentence naming the building block. Describe the role, not an
implementation. This sentence is the one the taxonomy carries.

## Why it exists

What goes wrong in a workflow that has no named place for this. Keep it to the
structural reason; the patterns hold the detailed failure modes.

## Inputs

What the primitive receives when the workflow reaches it.

## Outputs

What it hands back to the workflow.

## Behavior

What the primitive guarantees by itself, in three to five bullets.

## Connects to

The other primitives this one has a place for, and what goes there. State the
connection point only. Whether it must be filled, and with what values, is a
pattern's decision.

| Connection point | Primitive | What goes there |
| --- | --- | --- |
| … | … | … |

## Implementation approaches (illustrative, not requirements)

The nearest construct in each runtime, with a note where the runtime leaves
work to the implementation. Mappings are editorial judgment, not conformance
claims.

| Runtime | Construct | Notes |
| --- | --- | --- |
| … | … | … |

## Open questions

Genuine gaps only.
