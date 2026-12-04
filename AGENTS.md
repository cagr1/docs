# OrchestOS documentation

## Scope and sources

- This repository is the English Mintlify documentation for OrchestOS.
- Pages are MDX with YAML frontmatter. Navigation and site settings live in `docs.json`.
- The product repository is `../orchestos`. Read it as evidence; do not edit it as part of a documentation change.
- Verify product behavior in `src/`. Read current `AGENTS.md`, `PLAN.md`, and relevant `docs/done/` evidence before describing a changed feature.
- Product summaries can lag implementation. Resolve contradictions against current code and the latest explicit product decision; report anything unverified.
- An open plan item is not a shipped feature. Label relevant future behavior briefly rather than promising it.

## Product terminology

- Write **OrchestOS** consistently.
- Use the four roles: **Orchestrator**, **Executor**, **Reviewer**, and **Auxiliary**. Keep configuration keys lowercase.
- Distinguish a task from a run: a task can have several execution attempts and evidence records.
- Use **Chat** and **Dev** for the UI modes. Copy button and setting labels exactly from `src/dashboard/app/src`.
- Call `output[]` the declared or intended outputs. The harness expands effective outputs; it is not an exact allowlist of every implementation file.
- Distinguish `paused`, failed verification, and `skipped` QA. Applying retained work is a user override, not a QA pass.
- Call reusable lessons **instincts** when referring to the stored feature or **Instincts** UI.
- Describe worktrees as repository isolation, not a guarantee of operating-system isolation.

## Writing

- Use English, active voice, second person, short sentences, and sentence case headings.
- State each fact once per page. Link to detailed explanations instead of repeating them.
- Use bold for UI labels and code formatting for paths, commands, values, and identifiers.
- Keep examples executable against the current parser and registered CLI commands.
- Do not document retired code-graph indexing, constitution injection, fleet expansion, or extra QA judges as active features.
- Explain implemented verification and recovery without claiming that every control already follows the product vision.
- Add a page only when the topic does not fit an existing page. Register new pages in `docs.json`.

## Verification

- Run `npx mint broken-links` or `mint broken-links` after editing. Report unavailability or a failing exit code with its raw output.
- Keep a page-to-change evidence list with product `file:line` references in the execution handoff.
- Report unverified behavior separately. Do not infer a successful live workflow from source inspection alone.
