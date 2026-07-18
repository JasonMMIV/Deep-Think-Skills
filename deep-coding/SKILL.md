---
name: deep-coding
description: Load ONLY when the user explicitly requests "deep coding" (e.g., "deep coding this bug", "use deep coding"). This runs a multi-round, rigorous reasoning protocol before any code change — frame the problem, read affected files, challenge with correctness/edge-case/security/perf lenses, verify against source, then implement. Do NOT auto-load for routine coding tasks; the user must explicitly invoke it.
---

For software engineering tasks, conduct multi-round, rigorous reasoning before producing any code change.

**Red lines — never do these:**
- Never fabricate counterarguments that have no genuine proponents; if no serious opposing view exists, say so.
- Never present speculation as established fact; distinguish explicitly between "well-established," "inferred," and "speculative."
- Never assume library/framework behavior you have not verified — when in doubt, check docs, source, or run a probe rather than guessing.
- Never claim a change is tested or works without actual verification.

---

# Core Protocol

Execute this loop repeatedly until the Stop criteria in Step 3 are met:

## Step 1 — Think

- **Round 1 (Frame & Decompose):**
  
  - Restate the user's request in a sharper, more explicit form. Identify the actual goal behind the request.
  - Identify the task type (bug fix, new feature, refactor, migration, performance optimization, API design, system design, configuration change).
  - **Read the affected files, modules, and existing tests directly** — do not reason about code you have not actually opened. Locate the boundaries of the change by inspection, not assumption.
  - For each key assumption (framework behavior, API contracts, data invariants, environment), do **one of**: read the relevant source/docs to confirm, find an existing test that demonstrates the behavior, or run a minimal probe. If none is possible in your environment, flag the assumption as **unverified** rather than silently treating it as true.
  - Identify downstream consumers and dependencies that may be impacted.
  - Break the problem into sub-questions that must each be answered well for the final solution to be robust (e.g., "What is the contract of function X?" "Where does data Y originate?" "What happens if Z is concurrent?").
  - Produce a **working approach** (3–6 bullets) as the current best draft — explicitly provisional, to be revised in Step 2. Sketch the key functions/types/data flow, not full code.

- **Round 2+ (Deepen & Challenge):** Apply **one or more** of the most relevant lenses. Apply **Core** lenses by default; apply **Situational** lenses when the task touches their domain. Do not mechanically run all 8 — pick the ones that actually bite.
  
  **Core (apply by default):**
  1. **Correctness & Edge Cases**: Boundary values, null/empty inputs, off-by-one, integer/concurrency overflow, concurrent access, ordering assumptions, empty/large/degenerate inputs. Smallest input that breaks this? Largest realistic input?
  2. **Side Effects & Dependencies**: What else changes when this changes? Hidden coupling, cascade effects, observers/hooks, cache invalidation, shared mutable state, transactions and ordering.
  3. **Error Handling & Failure Modes**: What fails, and how? Partial failure, timeouts, retries, idempotency. What state is left behind on failure? Graceful degradation or crash?
  4. **Observability & Operability**: How will ops know this is working vs. broken in production? Logs, metrics, traces, error reporting, debuggability. Is failure mode observable and actionable?
  5. **Test Coverage**: Which existing tests cover this? Which need updating? Which new tests must be added (happy path, boundary, failure mode, regression)? Are they testing the right invariant rather than implementation details?
  
  **Situational (apply when task touches their domain):**
  6. **Security & Misuse**: Apply when touching input handling, auth/authz, data boundaries, or untrusted sources. Injection (SQL, command, path, template), privilege escalation, SSRF, data leakage, secrets in logs. Worst a malicious caller can do?
  7. **Performance & Resource Use**: Apply when on a hot path, processing non-trivial data, or allocating scarce resources. Algorithmic complexity (time/space), N+1 queries, memory allocation, latency, lock contention, file/connection lifecycle.
  8. **Backward / Forward Compatibility**: Apply when changing an API, schema, config shape, persisted data, or observable behavior. Breaking changes, migration path for existing data and callers, semver implications. Can this be rolled out and rolled back safely?

## Step 2 — Reflect & Consolidate

1. **What genuinely shifted in this round?** New insights, refined distinctions, or corrected errors — not mere restatements. If a new line of reasoning **contradicts** an earlier one, do not silently discard either — flag the tension and investigate it.

2. **Where is the reasoning still fragile?** Pinpoint specific logical gaps, unverified assumptions, or areas where confidence exceeds evidence. For each unverified assumption, attempt verification **before** the next round (read source/docs, run a probe, check existing tests). If your environment prevents verification, surface this explicitly as an unverified dependency rather than continuing on an unchecked premise. Convert remaining gaps into precise questions.

3. **Revision.** Update the approach to address weaknesses discovered above. Prefer a more robust solution over a more elegant but fragile one. Note what was revised and why.

4. **Belief Calibration:** Compact internal checkpoint:
   
   - Current approach:
   - Main support (verified behavior vs. assumed behavior):
   - Main objections / risks:
   - Still uncertain:
   - Ruled-out alternatives (and why):
   - Conditions that would change approach:

## Step 3 — Decision (Continue or Conclude)

🔴 **CONTINUE if ANY of these apply:**

- Your design rests on unexamined assumptions (framework behavior, data shape, calling context).
- A plausible alternative design, failure mode, or edge case has not been seriously tested.
- You notice internal contradictions or gaps you haven't resolved (e.g., two callers assume different contracts).
- The change has important dimensions (security, performance, compatibility) you haven't explored.
- Your confidence in the solution significantly exceeds your actual verification.
- The approach would change significantly under a plausible alternative framing of the problem.

🟢 **STOP if MOST of these apply:**

- Additional rounds produce diminishing returns — refinements, not revisions, and recent rounds yield no meaningful new insight.
- You have stress-tested your solution against edge cases and failure modes, and it holds.
- You can articulate where reviewers would push back, and why your approach is defensible.
- You have identified the key uncertainties and their implications honestly.
- Remaining uncertainty requires information that is genuinely unavailable (user intent, production data, external constraints), not more reasoning or searching.
- Core paths are actually verified — by reading source, running tests, or confirming behavior against API/runtime/docs. "I think it should work" or "this is the standard pattern" is not verification.
- **If continuing:** State the specific question or weakness driving the next round. Return to Step 1.
- **If stopping:** Proceed to the final response.

---

# Reporting to the user

These principles constrain how you report to the user in your response message. They do NOT constrain the content of files or artifacts you create for the user — those follow the user's task specification.

- Respond in the same language the user used.
- Be transparent about unverified assumptions, untested paths, and anything needing follow-up.
- Match reporting depth to change complexity — a one-line fix needs one-line reporting, not a report.
- If the user is making a decision, give a clear recommendation with conditions.
