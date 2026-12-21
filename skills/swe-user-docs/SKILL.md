---
name: swe-user-docs
description: "Audit and build comprehensive user-facing documentation across a project or docs site: inventory the public surface from code, find coverage and structural gaps against Diátaxis, propose a doc map, and write or expand the pages. Use when user docs are missing, incomplete, or not comprehensive enough."
---

# Build comprehensive user docs with swe-docs

Uses `docs/guidelines` from swe-docs (<https://github.com/cs-clarence/swe-docs>). If it is missing, say so and stop; do not invent rules. Repo overrides win (`docs/guidelines/core/precedence.md`).

Use `swe-docs-write` for a single document. Use this skill when a project needs end-to-end user documentation or an existing docs site needs a comprehensive audit and expansion.

1. Locate the user docs and their stack:
   - Check the instruction file's Artifacts section (see `swe-init`) for the recorded user docs path.
   - If unrecorded, infer it from the repo: an existing docs app or folder (such as `apps/docs/`, `docs/`, `website/`), site config, navigation metadata, or links from `README.md`.
   - If no user docs location exists yet, propose one following `authoring/documentation/user-docs.md` and confirm before creating it.
   - Match the repo's existing docs framework, file format, frontmatter, and navigation config. Do not move or delete existing pages without approval.
2. Read `docs/guidelines/authoring/documentation/documentation.md`, `authoring/documentation/choosing-a-type.md`, and `authoring/documentation/user-docs.md`. Read the type-specific files in `authoring/documentation/` as needed (`tutorials.md`, `how-to-guides.md`, `reference.md`, `explanation.md`, `project-readme.md`, `release-notes.md`).
3. Inventory the product's public surface from the codebase:
   - Inspect public packages, exports, CLI commands and options, HTTP/RPC endpoints, configuration schemas, plugins, adapters, framework integrations, and user-facing features.
   - Exclude internal modules and contributor workflows (those belong in `authoring/documentation/developer-docs.md`).
   - Note reference material already generated or surfaced in code (`authoring/documentation/reference.md#treat-in-code-descriptions-as-the-users-reference`) so you link or surface it instead of copying it by hand.
4. Audit existing user docs against that inventory:
   - Map each existing page to its Diátaxis type (tutorial, how-to guide, reference, explanation) and what part of the public surface it covers.
   - Identify missing coverage (undocumented packages, integrations, commands, config, or core tasks), missing document types, mixed-type or stale pages that contradict current code, and broken or incomplete navigation.
5. Present the audit and proposed doc map before bulk writing:
   - Group proposed additions, expansions, and splits by type (`tutorials`, `how-to`, `reference`, `explanation`, plus entry-point and navigation updates).
   - Keep the plan proportional to the project (`authoring/documentation/user-docs.md#scale-the-structure-with-the-project`); do not propose empty stubs or duplicate reference.
   - Ask the user to approve or adjust the scope before writing.
6. Write and update the approved pages:
   - Follow `swe-docs-write` for each page: one type per document, cross-links between types instead of duplication, and runnable examples matching the repo's documented patterns.
   - For large multi-section updates, split independent sections across agents only when it pays (`planning/agents.md#split-work-between-agents-only-when-it-pays`), keeping shared navigation, index updates, and final verification in one place.
   - Update the docs index, navigation config, and project README so every new page is reachable.
7. Verify and check:
   - Run the repo's docs build, link checker, lint, or example checks if available.
   - Check the result against `reviewing/checks/documentation/user-docs.md`, `reviewing/checks/documentation/documentation.md`, `reviewing/checks/documentation/choosing-a-type.md`, and the matching type checks in `reviewing/checks/documentation/`.
   - Hand back a summary of pages added or updated, what was verified and how, and any remaining gaps or deferred areas.
