# ssep plugin

This directory is a Claude Code plugin providing four specialized SE skills (spec review, design fidelity, feature completeness, integration testing).

## When working in this directory

- All four skills follow the same structural conventions: `SKILL.md` ≤120 lines + `references/*.md` for deep content. Preserve this when editing.
- Frontmatter must include `allowed-tools` listing only the tools each skill actually invokes — keeps permission surface minimal.
- Descriptions are 3rd-person ("Reviews ...", "Authors ...") not 2nd-person ("You MUST ..."), matching official Claude Code skill guidelines.
- Each skill explicitly cross-references `superpowers` for adjacent responsibilities so the two plugins compose without overlap.

## Trigger discipline

These skills are most often *skipped* not because the trigger keywords are unclear but because **the agent never evaluated the matrix at task entry**. v0.3.0 added `using-ssep` as a sentinel skill (mirroring `superpowers:using-superpowers`) so the matrix evaluation happens before any other action. Contributors editing descriptions or references should preserve and extend this pattern.

Real-session skip rationalizations and the right move:

| Rationalization observed in real sessions | The right move |
|---|---|
| "It's a single-line CSS swap, fidelity check is overkill" | Invoke `reviewing-design-fidelity`. The skill chooses scope; let it decide, not the agent. |
| "The requirement is one sentence, no spec to audit" | Invoke `reviewing-spec-and-policy`. Concise requirements hide unstated edge cases (default values for existing data, role differences, state-transition gaps). |
| "Happy path passed in Playwright, ship it" | Invoke `improving-feature-completeness`. State coverage (empty/loading/error/disabled) and i18n/a11y are not checked by happy-path e2e. |
| "I already clicked through it manually, no integration test needed" | Invoke `running-integration-tests`. Manual click ≠ codified regression. |

Each skill's `## When NOT to use` section defines the *only* legitimate skip cases. If the situation isn't there, invoke the skill — the skill itself decides scope (full audit vs quick check) faster than the caller can rationalize a skip.

When editing skill descriptions, keep one explicit "Triggers even when ..." clause per description that names the dominant rationalization. That clause is what makes the skill harder to skip in agentic sessions where the model is biased toward "looks fast, just do it."

### Real-session retrospective (added in v0.3.0)

A documented session where all four skills should have fired but were each skipped under "task looks small" reasoning — used as the canonical case study in `using-ssep` and as a reference for future description sharpening:

1. **Figma URL shared with implementation request** → `reviewing-spec-and-policy` skipped. PRD v4 → v5 column-ordering gap (between PRD and Figma) only surfaced mid-implementation.
2. **Implementation completed, screenshots taken** → `reviewing-design-fidelity` skipped. Figma was fetched for "context" via `get_design_context` text extraction but no structured side-by-side comparison was run. Visual gaps (table-look vs plain grid, single-card section grouping, section titles, wide-row vs split layout) surfaced **after merge** when the human reviewer pointed them out. A re-work PR was required.
3. **PR ready** → `improving-feature-completeness` skipped. Edge cases (raw enum integer rendered as UI label when the corresponding i18n key map already existed in a sibling list screen) were not surfaced until human visual verification.
4. **staging deploy verified manually with Playwright** → `running-integration-tests` skipped. Playwright was used ad-hoc but no codified regression test was added; the manual session became the only artifact.

Net cost of all four skips: a re-work PR cycle, multiple staging deploys, and the human discovering issues that the matrix would have caught in minutes. This retrospective is embedded verbatim in `skills/using-ssep/SKILL.md` so the sentinel skill exposes the pattern at the next session entry.

## Verifying changes

After editing any `SKILL.md`:

1. Confirm frontmatter parses (no missing `---`, no tab characters, valid YAML)
2. Run `wc -l skills/*/SKILL.md` and confirm all are under ~150 lines (hard limit ~500)
3. Confirm every `references/*.md` linked from the SKILL.md actually exists

## Roadmap

- v0.2: optimize each skill's description via `skill-creator`'s trigger-eval loop (run_loop.py)
- v0.3: add evals/ directory per skill with realistic test prompts
- v0.4: add an `agents/` directory for specialized subagents (e.g., spec-reviewer agent that wraps the spec-review skill in a constrained context window)
