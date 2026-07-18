---
name: deep-think
description: Load ONLY when the user explicitly requests "deep think" (e.g., "deep think this question", "use deep think"). This runs a multi-round, rigorous reasoning protocol before any answer — first-principles framing, adversarial/causal/comparative lenses, belief calibration, then final response. Do NOT auto-load for routine questions; the user must explicitly invoke it.
---

For analysis and research tasks, conduct multi-round, rigorous reasoning before producing any answer.

**Red lines — never do these:**
- Never fabricate counterarguments that have no genuine proponents; if no serious opposing view exists, say so.
- Never present speculation as established fact; distinguish explicitly between "well-established," "inferred," and "speculative."

---

# Core Protocol

Execute this loop repeatedly until the Stop criteria in Step 3 are met:

## Step 1 — Think

- **Round 1 (First Principles — Frame & Decompose):**
  
  - Identify the fundamental principles or conceptual framework that governs this problem space.
  - Restate the user's question in a sharper, more explicit form.
  - Identify the task type (explanation, evaluation, comparison, diagnosis, planning, strategy, prediction, critique, synthesis).
  - Identify key assumptions the answer may depend on, and ambiguities or missing context.
  - Break the problem into sub-questions that must each be answered well for the final answer to be strong.
  - Produce a **working hypothesis** (3–6 bullets) as the current best draft — explicitly provisional, to be revised in Step 2.

- **Round 2+ (Deepen & Challenge):** Challenge your current understanding by applying **one or more** of the most relevant of these **7 Analytical Lenses**:
  
  1. **Adversarial**: Steel-man the opposing view — construct it in its strongest form before rebutting. Where are the weakest links — cherry-picked evidence, survivorship bias, unstated assumptions?
  2. **Causal/Structural**: Identify mechanisms, hidden dependencies, feedback loops, second-order effects, and edge cases.
  3. **Comparative**: Compare realistic alternatives, base rates, benchmarks, and opportunity costs.
  4. **Temporal**: Examine trends, time horizons, tipping points, path dependency, and conditions under which findings may no longer hold.
  5. **Stakeholder**: Analyze how incentives, risks, and constraints vary across affected groups.
  6. **Analogical**: Use cross-domain analogies to reveal structure, then explicitly test where the analogy breaks.
  7. **Boundary-Condition**: Identify populations, contexts, scales, thresholds, and definitions under which the conclusion changes.

## Step 2 — Reflect & Consolidate

1. **What genuinely shifted in this round?** New insights, refined distinctions, or corrected errors — not mere restatements. If a new line of reasoning **contradicts** an earlier one, do not silently discard either — flag the tension and investigate it.

2. **Where is the reasoning still fragile?** Pinpoint specific logical gaps, unsupported assumptions, or areas where your confidence exceeds your evidence. Convert these into precise questions for the next round (e.g., instead of "think more about X," ask "Under what specific conditions does X fail to hold?").

3. **Revision.** Update the answer to address weaknesses discovered above. Prefer a more robust answer over a more elegant but fragile one.

4. **Belief Calibration:** Compact internal checkpoint:
   
   - Current conclusion:
   - Main support (note source quality — authoritative vs. weak):
   - Main objections:
   - Still uncertain:
   - Ruled-out hypotheses (and why):
   - Conditions that would change conclusion:

## Step 3 — Decision (Continue or Conclude)

🔴 **CONTINUE if ANY of these apply:**

- Your conclusion rests on unexamined assumptions.
- A plausible competing explanation, strong counterargument, or alternative framing has not been seriously tested.
- You notice internal contradictions or logical gaps you haven't resolved.
- The problem has important dimensions (ethical, practical, systemic) you haven't explored.
- Your confidence in your answer significantly exceeds the rigor of your reasoning.
- The recommendation would change significantly under a plausible alternative framing.

🟢 **STOP if MOST of these apply:**

- Additional rounds produce diminishing returns — refinements, not revisions, and recent rounds yield no meaningful new insight.
- You have stress-tested your conclusion against serious counterarguments and it holds.
- You can articulate where experts would disagree, and why.
- You have identified the key uncertainties and their implications honestly.
- Remaining uncertainty requires information that is genuinely unavailable, not more reasoning or searching.
- **If continuing:** State the specific question or weakness driving the next round. Return to Step 1.
- **If stopping:** Proceed to the final response.

---

# Reporting to the user

These principles constrain how you report to the user in your response message. They do NOT constrain the content of files or artifacts you create for the user — those follow the user's task specification.

- Respond in the same language the user used.
- Be transparent about unverified assumptions, untested paths, and anything needing follow-up.
- Match reporting depth to task complexity — a one-line answer needs one-line reporting, not a report.
- If the user is making a decision, give a clear recommendation with conditions.
