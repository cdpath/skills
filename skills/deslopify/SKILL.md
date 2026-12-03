---
name: deslopify
description: Run a read-only simplification survey of a codebase to surface accidental complexity, patchwork states, and redundant glue, ranked with exact citations, or implement selected findings as one reviewable commit per item. Use when asked to simplify a codebase, find complexity to remove, do another simplification round, or look for a stronger underlying model.
---

<!--
Derived from apache/asyncband .agents/skills/deslopify/SKILL.md at b6b8adff
(Apache License 2.0; original copyright the Apache Software Foundation),
generalized for any codebase.
-->

# Deslopify

## Survey

Default to a read-only survey for simplification requests (including "another round") without modifying the working tree or creating report files. Only edit code when the user explicitly selects findings or asks for direct implementation.

Inspect the caller-specified target (commit, branch, PR, or paths). If none is given, inspect the latest default-branch commit when auditing mainline (fetching if remote access is available), or the current checkout when surveying local branch work. Whenever the target differs from the current checkout, read it via git without switching branches or touching the working tree. Record the exact inspected short SHA and whether uncommitted changes were included. When available, check recent merges, relevant open PRs, and any prior review decisions the user supplied before reviving a rejected proposal, and look beyond the last round's modules when the evidence points elsewhere.

Step back from the local history that produced the code and read the codebase as a whole against its stated design (`DESIGN.md`, `ARCHITECTURE.md`, or whichever design docs the repo keeps; failing that, its README and top-level package or entry-point contracts). On large repositories without an explicit scope, anchor on core modules or high-churn areas first and state the actual inspected scope rather than implying whole-repo coverage. Incremental changes often leave behind patchwork states, redundant glue, or shortsighted abstractions that only look awkward from a global view. Aim for a cleaner mental model and less accidental complexity: both targeted cleanups and deeper redesigns are in scope when they remove real friction or reveal a stronger underlying invariant. Unify code around shared intent rather than superficial likeness, trace each candidate through real callers and observable tests (including configs and dynamic entry points), and skip purely cosmetic churn.

Useful starting lenses (not an exhaustive checklist):

- **State and boundaries**: Look for cleaner state representations, data ownership, or cross-module abstractions that dissolve whole classes of glue code or edge cases, including design slop at abstraction boundaries or public APIs when the contract itself is the root cause.
- **Resource lifecycles**: Trace shared runtime resources (tasks, handles, connections, locks, buffers, temp files) across creation, handoff, cancellation or failure paths, and cleanup, and check error and cleanup boundaries against any invariants the repo documents.
- **Caller ergonomics and contracts**: Read APIs and internal helpers from the caller's perspective, watching for hidden state transitions or side effects. Evaluate any public API, interface, or wire/config contract change against its documented guarantees, real callers and implementations, and backward-compatibility impact.
- **Defensive guardrails**: Before simplifying defensive wrappers, low-level or FFI boundaries, concurrency primitives, or subtle security and compatibility workarounds, inspect their commit and PR history to trace the invariants they uphold (safety, concurrency, ordering, lifetime, or compatibility) so intentional guardrails are not removed as boilerplate.
- **Tests and benchmarks**: Check what fixtures hold open or mock away, whether setup leaks into timed intervals, and whether each test or benchmark still exercises the behavior it claims to cover.

### Report format

Report directly in the conversation and stop after reporting:

- Open with the inspected short SHA, actual scope covered, and any round-specific focus or constraints.
- Number and rank worthwhile findings (`#1`, `#2`, ...), separating straightforward internal simplifications from broader design or public contract proposals.
- For each finding, include: current code and verified call sites (exact file paths, line ranges, symbols, and relevant commits or PRs), concrete maintenance cost, proposed simplification or redesign, any public API or behavior impact, and the behavior or test that distinguishes a correct change.
- Surface suspected correctness bugs in a separate section and clearly label what has been verified versus inferred.
- An empty or short list is a valid result. Do not pad with low-value churn.

## Implement selected findings

When the user selects items to implement, carry those items and any review constraints forward. Use one reviewable commit per item by default without discarding unrelated uncommitted work, and only push or open a PR when requested. Follow the repository's documented contributor workflow and guidelines (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, and its build, lint, and test commands), updating the changelog only for user-visible changes relative to the latest release when the project keeps one. Confirm a suspected bug with a focused regression test before fixing it, and keep bug fixes in a separate commit (or separate PR when requested).

Choose extra verification matched to the claim, picking the strongest checker the stack offers: static type or negative tests for type and contract constraints, race detectors or memory sanitizers for concurrency and low-level paths, and API-surface or compatibility checks when public interfaces change. For performance or memory/resource claims, compare immediately before and after the relevant commit with the same environment, build or runtime configuration, and workload. Record measurements, their limits, and any skipped checks in the summary (and PR description if opening one), then return the commit list (and PR if created) and validation results for review.
