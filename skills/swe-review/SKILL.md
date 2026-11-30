---
name: swe-review
description: "Review a change, diff or pull request using the swe-docs reviewing checks and the repo's documented patterns. Use when asked to review code, a plan, or agent output."
---

# Review with swe-docs

Uses `docs/guidelines` from swe-docs (<https://github.com/cs-clarence/swe-docs>). If it is missing, say so and stop; do not invent rules. Repo overrides win (`docs/guidelines/core/precedence.md`). If a skill named below is not installed, follow the guideline files it covers.

1. Read `docs/guidelines/reviewing/process.md` and `reviewing/feedback.md`.
2. Use `reviewing/by-tier.md` to pick checks for the change's risk tier, then read the matching files in `reviewing/checks/`.
3. For code changes, check them against the repo's documented patterns in `docs/patterns/` (or the Patterns section of its contributor docs): the approach and libraries the repo already uses for recurring problems. Read the index and the files for the areas the change touches, or read the Patterns section directly when it is the pattern source. A deviation is a finding unless the change uses the existing pattern, updates the pattern docs in the same change, or replaces the pattern deliberately as its own change. Do not infer a pattern from a single occurrence.
4. High-risk security changes: `reviewing/checks/threat-review.md`. Plans: `reviewing/checks/planning/`.
5. If you are an agent doing the review, read `reviewing/agents.md` whatever the author was; it also covers reviewing agent output.
6. If work was split between agents, check it against `reviewing/checks/planning/agents.md`. At Medium risk and above, including solo work, confirm every agent-authored part was checked by someone other than its author. Follow [the independent review gate](references/independent-review-gate.md) for reviewer independence, revision coverage, verdicts and re-review.
7. Report findings in the format from `reviewing/feedback.md`. For a required independent review, also report the reviewed revision and scope, checks and gaps, and an explicit PASS or BLOCKED verdict as defined by the gate.
