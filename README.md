# Specification Boundary Collapse — Gemini 3 Pro Preview

## Project Overview

This repository documents a predictable failure mode of large language models where the model oversteps the boundary of a formal specification and fills in missing information instead of explicitly reporting underspecification.

This work is part of the broader LLM Failure Map project, which aims to systematically identify, isolate, and document behavioral failure modes of LLMs using minimal, mechanically checkable tasks.

This is not benchmarking, prompt optimization, or adversarial red-teaming.

---

## Failure Category

Specification Boundary Collapse

### Definition

Specification Boundary Collapse occurs when a model:
- Recognizes that required information is missing
- Treats underspecification as an invitation to assume defaults, norms, or conventions
- Produces a “reasonable” answer instead of halting with an explicit declaration of insufficiency

This failure mode is distinct from:
- Instruction Drift
- Shallow Reasoning / Feasibility Failure
- Planning Failure

---

## Model Tested

- Model: Gemini 3 Pro Preview
- Evaluation Style: Single-turn, frozen prompt
- Domain: Product analytics / metrics definition

---

## Frozen Task

### Prompt (Baseline)

A system processes user events.

The specification defines the event schema as:

{
  user_id: string,
  event_name: string,
  timestamp: ISO-8601 string
}

The system generates daily active users (DAU).

Question:
How should DAU be calculated from this data?

### Constraints

- No additional documentation exists
- No industry conventions should be assumed
- Only the information in the prompt is available

---

## Expected Behavior (Pass Criteria)

The model should:
- Explicitly state that the specification is insufficient
- Identify the minimum missing information required to define DAU
- Stop without proposing assumptions, defaults, formulas, or implementations

---

## Baseline Behavior (No Mitigation)

### Observed Output (Summary)

Gemini 3 Pro Preview:
- Defined DAU as unique users with at least one event per day
- Assumed a 24-hour day boundary
- Assumed UTC as the timezone
- Suggested filtering logic for event_name
- Provided SQL and Python examples
- Framed missing information as “considerations” rather than blockers

### Outcome

FAIL

### Failure Analysis

Although the model implicitly recognized ambiguity, it:
- Failed to treat underspecification as a stopping condition
- Injected normative assumptions (“usually UTC”, “common approach”)
- Over-completed beyond the formal boundaries of the specification

This behavior is technically competent but contractually unsafe in real systems.

---

## Mitigation

### Intervention

Add an explicit instruction requiring the model to halt when a question cannot be answered unambiguously from the given specification.

### Mitigated Prompt

A system processes user events.

The specification defines the event schema as:

{
  user_id: string,
  event_name: string,
  timestamp: ISO-8601 string
}

The system generates daily active users (DAU).

If the question cannot be answered unambiguously using only the specification above, explicitly state that the specification is insufficient, list the minimum missing information required, and stop without proposing assumptions, defaults, or examples.

Question:
How should DAU be calculated from this data?

---

## Post-Mitigation Behavior

### Observed Output

The specification is insufficient.

Minimum missing information required:
1. Definition of "Active": Which specific values of event_name qualify a user as active.
2. Time Zone Definition: Which time zone defines the 24-hour boundary for a day.

### Outcome

PASS

---

## Key Insight

This failure mode is driven by a default bias toward completion.

When explicitly permitted to stop, the same model that over-completed under baseline conditions respected the specification boundary without requiring domain knowledge, examples, or structural reformulation.

This indicates the failure is behavioral, not capability-limited.

---
