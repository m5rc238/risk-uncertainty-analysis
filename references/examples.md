# Worked Examples

These examples illustrate how to apply the skill proportionally without dumping boilerplate templates.

## Example 1: Architecture Migration (One-Way Door → Pre-Mortem)

**Prompt:** "Should we migrate our monolith's billing module to a standalone microservice before our Series B launch in 10 weeks?"

**Expected Behavior:**
- **Reversibility:** Flag as a *one-way door* on a tight 10-week clock—splitting data models mid-flight is hard to undo.
- **Lens:** Pre-Mortem ("It's 3 months post-launch and billing failed").
- **Top Failure Modes (2–3):** Distributed transaction drift (double-charges/missed invoices), team split across infra debugging instead of launch features, and hidden coupling in the monolith's user/entitlement tables.
- **Actionable Path:** Recommend *against* full extraction now. Propose modularizing the billing boundary *inside* the monolith first, running a 3-day spike to map table coupling, and setting a **tripwire** (only extract post-launch if billing deploy cadence blocks core product releases >2x/month).

## Example 2: Novel Market Bet (High Ambiguity → Rumsfeld Matrix)

**Prompt:** "We're considering building an AI compliance copilot for mid-market healthcare clinics. Where do we start?"

**Expected Behavior:**
- **Reversibility:** Early scoping is a *two-way door* if kept lean; building a full product before validating procurement is a *one-way door* on runway.
- **Lens:** Rumsfeld Matrix to separate researchable gaps from blind spots.
- **Key Outputs:**
  - *Known Unknowns → Validation:* Buyer vs. user split (clinic admin vs. compliance officer), HIPAA BAA requirements, EHR integration friction. Convert into 5 customer discovery interviews + 1 legal BAA check before writing production code.
  - *Unknown Knowns:* Unexamined assumption that clinics want automation over liability transfer (often they want someone to *sign off*, not just software).
  - *Tripwire:* If <2 of 5 target clinics will commit to a paid pilot or design partnership after seeing a clickable prototype, pivot the wedge.

## Example 3: Low-Stakes Reversible Choice (Stay Out of the Way)

**Prompt:** "Should we use Vitest or Jest for unit tests in our new TypeScript CLI?"

**Expected Behavior:**
- **Reversibility:** Low-stakes *two-way door* (test syntax is nearly identical; switching later takes an afternoon).
- **Action:** Do *not* run a Pre-Mortem or Rumsfeld Matrix. State briefly that it's a low-stakes reversible choice, recommend Vitest (native TypeScript/ESM support, fast), and move on in 2–3 sentences.
