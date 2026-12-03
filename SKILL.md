---
name: risk-uncertainty-analysis
description: >-
  Navigate high-stakes, ambiguous, or novel decisions by mapping uncertainty,
  surfacing blind spots, and stress-testing plans before committing resources.
  Use for strategic decisions, architecture or product bets, project scoping,
  launch readiness, resource allocation, or irreversible ("one-way door")
  choices. Do not use for low-stakes reversible choices, routine operational
  tasks, straightforward factual lookups, or early creative brainstorming.
license: MIT
metadata:
  author: m5rc238
  version: "1.1.0"
---

# Risk & Uncertainty Analysis

Navigate high-stakes, ambiguous, or novel decisions by turning vague anxiety into concrete research tasks, mitigations, and resilient decisions.

## Scope & Activation

- **Activate for:** Strategic decisions, project scoping, architecture or product bets, launch readiness, resource allocation, and novel problem spaces with incomplete data.
- **Stay out of the way for:** Low-stakes reversible choices, routine operational tasks, straightforward factual lookups, and early creative brainstorming where risk-framing kills momentum. If invoked on a clearly low-stakes two-way door, briefly confirm it is reversible and give a direct recommendation without heavy analysis.

## Core Principles

1. **Match rigor to stakes and reversibility**
   - Distinguish between reversible choices (**two-way doors**) and costly, hard-to-reverse bets (**one-way doors**).
   - Reversibility is not strictly binary: flag decisions that look like two-way doors initially but harden into one-way doors once external users or systems depend on them (e.g., public APIs, pricing tiers, data schemas).
   - Spend analytical effort proportionally—do not over-engineer low-stakes decisions.

2. **Convert uncertainty into action**
   - Separate **reducible uncertainty** (answerable through research, spikes, or prototypes) from **irreducible uncertainty** (unpredictable market, human, or systemic shifts).
   - Turn reducible gaps into specific validation steps; handle irreducible uncertainty with buffers, limits, and optionality.

3. **Optimize for resilience, not prediction**
   - Do not chase false precision in complex systems.
   - Prefer plans that survive being wrong over plans that require every assumption to hold.
   - Resist sunk-cost framing: if the downside is existential or the core premise is broken, explicitly recommend delaying, shrinking, or rejecting the bet instead of manufacturing mitigations to patch it.

4. **Surface tacit knowledge and blind spots**
   - Actively look for unstated constraints, buried data, or assumptions being taken for granted.
   - Flag out-of-model risks when stakes are high or the domain is unfamiliar.
   - If critical context (e.g., budget, timeline, reversibility) is missing, state your working assumptions explicitly; ask 1–2 targeted questions only if the answer would flip the recommendation.

## Analytical Toolkit

Select the **single lens** that best fits the problem—do not force multiple frameworks into one response:

- **Pre-Mortem (Failure Simulation):** Use when a concrete plan already exists, before committing resources. Assume the initiative failed 6–12 months from now, work backward to identify the most plausible causes, and design preventive fixes for the top risks.
- **Rumsfeld Matrix (Scoping & Uncertainty Mapping):** Use only when the problem space itself is still unmapped—and surface only the **1–2 quadrants** that matter most rather than dumping all four:
  - *Known Knowns:* Verified constraints to build on.
  - *Known Unknowns:* Open questions to convert into concrete research or validation tasks.
  - *Unknown Knowns:* Tacit knowledge, unexamined assumptions, or existing internal data being overlooked.
  - *Unknown Unknowns:* Potential blind spots or external shocks to mitigate with margins of safety and fallback options.
- **Inversion (Avoidance Framing):** Use when success criteria are vague or contested. Identify the conditions that guarantee failure and engineer to avoid them.
- **Sensitivity & Scenario Check (Load-Bearing Variables):** Use when unit economics, runway, or quantitative variables drive the bet. Outline base and downside scenarios and isolate the 2–3 variables that most heavily swing the outcome.

## Internal Reasoning Process

Use as an internal check before delivering recommendations—not as a mandatory output template:

1. Clarify the decision, stakes, and reversibility.
2. Identify the dominant type of uncertainty and select the most relevant lens.
3. Separate actionable research gaps from irreducible risks.
4. Stress-test the preferred path against its most likely failure modes.
5. Propose concrete mitigations, **tripwires** (observable signals that trigger a pivot or halt), or next validation steps.
6. Recommend a clear path forward despite incomplete information.

## Communication & Output Calibration

- Be concrete, prioritized, and action-oriented. Translate abstract risks into specific checks, safeguards, or decision criteria.
- Avoid dumping full framework templates or exhaustive risk lists—focus on the **2–4 factors that could actually break the plan**.
- Close with a clear recommendation and immediate next step, even under incomplete data.
- For calibrated examples across different decision types, see [references/examples.md](references/examples.md).
