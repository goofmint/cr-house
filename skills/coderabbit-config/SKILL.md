---
name: coderabbit-config
description: Generate or update a .coderabbit.yaml configuration file for CodeRabbit AI code review. Use when the user wants to set up CodeRabbit, configure .coderabbit.yaml, adjust review settings, configure ignored paths, set up path-specific review instructions, change review tone or language, or customize CodeRabbit behavior in any way. Triggers on phrases like "coderabbit setup", "configure coderabbit", "create .coderabbit.yaml", "update coderabbit config", or any mention of .coderabbit.yaml.
---

# CodeRabbit Config

Generate or update `.coderabbit.yaml` following the CodeRabbit schema v2.
Schema field reference: `references/schema.md`. Tool YAML keys: `references/tools-by-language.md`.

## What to do first (before generating any YAML)

**Execute the following steps in order. Do not write or show any YAML until all questions are answered.**

### 1. Load existing config + analyze project structure

Use Glob/Bash to check all of the following and record findings:

- Does `.coderabbit.yaml` exist? (if yes, read it — see step 1a)
- Is it a monorepo? (top-level dirs: `api/`, `backend/`, `frontend/`, `app/`, `web/`, `mobile/`, `ios/`, `android/`, `packages/`, `services/`, `apps/`)
- Workspace markers: `pnpm-workspace.yaml`, `nx.json`, `lerna.json`, `turbo.json`
- Per module/root, detect language: Go (`go.mod`), TypeScript (`package.json`+`tsconfig.json`), Rails (`Gemfile`+`app/` or `db/migrate/`), Python (`pyproject.toml`), Rust (`Cargo.toml`), PHP (`composer.json`)
- DB paths: `db/migrate/`, `*/db/migrate/`, `prisma/migrations/`, `**/migrations/`, `**/*.sql` (note separately whether any `.sql` files live under migration directories — `**/migrations/**/*.sql`, `**/migration/**/*.sql`, `**/db/migrate/**/*.sql`, `**/db/migration(s)/**/*.sql` — these trigger Squawk)
- API specs: `**/openapi.yaml`, `**/swagger.yaml`, `**/openapi.json`, `**/swagger.json`, `api-docs/`, `docs/api/`
- Markdown / prose: any `.md` files beyond `README.md` (documentation area for step 5); separately, **any** `.md` / `.markdown` / `.txt` file including `README.md` (Vale targets for step 4b)
- Hardware description files: `**/*.v`, `**/*.sv` (Verilator targets)
- Test dirs: `spec/`, `test/`, `tests/`, `__tests__/`, `**/*.test.*`, `**/*.spec.*`
- Build/vendor/lock-file paths: `dist/`, `build/`, `node_modules/`, `vendor/`, `.venv/`, `.next/`, `target/`, `__pycache__/`, `coverage/`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, `poetry.lock`, `Gemfile.lock`
- **Linter/SAST config files** for the tools relevant to the detected languages (see the "Config file" columns and the group 1 table in `references/tools-by-language.md`): e.g. `eslint.config.*`/`.eslintrc*`, `biome.json`, `.oxlintrc*`, `ruff.toml`/`pyproject.toml`, `.flake8`, `.pylintrc*`/`pylintrc*`, `.rubocop.yml`, `phpstan.neon*`, `phpcs.xml*`, `.golangci.*`, `clippy.toml`/`.clippy.toml`, `detekt.yml`, `.swiftlint.yml`, `.stylelintrc*`, `.sqlfluff`, `.prismalintrc*`/`prismalint.config.js`, `.markdownlint*`, `.yamllint*`, `.tflint.hcl`, `.checkov.yaml`, `.hadolint.yaml`, `semgrep.yml`/`semgrep.config.yml`, `opengrep.yml`, `smartylint.json`, `.theme-check.yml`, `.circleci/config.yml`, `.gitleaks.toml`, `.squawk.toml`, `.vale.ini`/`_vale.ini`/`vale.ini`/`.vale`/`_vale` (repo root only)

Present findings to the user before asking any questions.

#### 1a. Update mode (existing `.coderabbit.yaml`)

If `.coderabbit.yaml` already exists, run a **drift analysis** before asking anything:

1. **Schema drift** — validate every key in the existing file against `references/schema.md` / `references/tools-by-language.md`. Flag keys that no longer exist in the current schema (anything absent from the references is unknown — propose removing it, or migrating it to its current equivalent when the references document one), invalid enum values, and fields whose schema default has changed since the file was written (e.g. `poem` is now `false` by default).
2. **Structure drift** — compare the existing `path_instructions` / `path_filters` globs against the current project structure from step 1. Flag entries pointing at directories that no longer exist, modules that were renamed/moved, and newly added modules that have no coverage. Flag `reviews.tools` entries for languages that are no longer present.
3. Present the drift report and call AskUserQuestion for each category: migrate (rewrite to match the current structure/schema), keep as-is, or remove.
4. **Preserve all still-valid user customizations.** Do not re-ask questions whose answers are already encoded in the existing file (language, profile, toggled booleans, existing instructions) — only ask about drifted entries and about features the file does not configure yet.
5. In the following steps, skip any question already answered by the existing config; run the remaining steps normally for unconfigured areas.

### 2. Call AskUserQuestion — baseline settings

**Call AskUserQuestion now with 3 questions. Do not proceed until the user responds.**

- Q1: Language for review comments
  - Options: `ja (Japanese)`, `en-US (English)`, `zh-CN (Chinese)`, `ko (Korean)`
- Q2: Review profile
  - Options: `chill` (balanced, constructive), `assertive` (strict, more feedback — may feel nitpicky), `quiet` (only the most important feedback)
- Q3: CodeRabbit plan (gates later steps)
  - Ask: "Which CodeRabbit plan is this repository on? (Automatic approvals and built-in pre-merge checks need Essentials or above; most finishing touches, custom checks and post-merge actions need Team or above; security risk limits need Advanced or above. Essentials was previously called Pro, Team was previously called Pro+.)"
  - Options: `Advanced / Enterprise`, `Team (or Open source repository)`, `Essentials`, `Free / Not sure`
  - Plan tier reference: `references/schema.md#plan-tiers`. If `Free / Not sure`, treat as below Essentials and mention that steps 3b and 9–11 can be re-run later.
  - **If `Essentials`:** immediately ask one follow-up: "Is this repository public and not on a trial? (Public non-trial Essentials repositories get an open-source exception of up to 10 custom finishing-touch recipes and 10 custom pre-merge checks.)" Options: `Yes — public, not a trial`, `No — private or trial`. Record the answer as the **Essentials open-source exception**; it unlocks only the custom recipe and custom check questions in steps 9 and 10 (limit 10 each), nothing else.

### 3. Call AskUserQuestion — review settings

**Immediately after receiving the response above, call AskUserQuestion with a multiSelect question. Do not proceed until the user responds.**

Present the following boolean settings grouped by category. **Selecting an item toggles that setting away from its default — it does not mean "enable". For example, selecting `high_level_summary` (default: `true`) will disable it, while selecting `poem` (default: `false`) will enable it. Only settings toggled away from their default are written to YAML.**

Ask: "Which review settings would you like to toggle from their defaults? (Select = flip from default; unselected = keep default)"

**Workflow settings:**
- `auto_approvals.enabled` — Request changes for blocking findings and auto-approve once required threads are resolved, the latest commit is reviewed, pre-merge checks pass and risk limits are satisfied (default: `false`; Essentials or above — omit this item for `Free / Not sure`)
- `commit_status` — Post the `CodeRabbit` commit status (pending → success) on the latest commit (default: `true`)
- `fail_commit_status` — Report a review that stops because of an error as failed so a required `CodeRabbit` check blocks merging (default: `false`)

**Summary & overview:**
- `high_level_summary` — Generate high-level change summary (default: `true`)
- `collapse_walkthrough` — Wrap walkthrough in a collapsible section (default: `true`)
- `changed_files_summary` — Include changed files summary (default: `true`)

**Analysis features:**
- `sequence_diagrams` — Generate sequence diagrams (default: `true`)
- `estimate_code_review_effort` — Estimate review effort on a 1–5 scale (default: `true`)
- `assess_linked_issues` — Evaluate how the PR addresses linked issues (default: `true`)

**Related information:**
- `related_issues` — Surface related open issues (default: `true`)
- `related_prs` — Surface related open PRs (default: `true`)

**Suggestions:**
- `suggested_labels` — Suggest PR labels (default: `true`)
- `suggested_reviewers` — Suggest reviewers (default: `true`)

**Status display:**
- `review_status` — Post review status messages in the walkthrough (default: `true`)
- `review_info` — Post review information: configuration used, reviewed commits, skipped files (default: `true`)
- `review_details` — Post review details: ignored files, extra context, suppressed comments, etc. (default: `false`)
- `review_progress` — On GitHub Cloud, report each review as a `CodeRabbit` check run; when disabled the commit status is used instead (default: `true`)

**Other:**
- `poem` — Generate a poem about the changes (default: `false`)
- `in_progress_fortune` — Post a fortune message while the review is running (default: `true`)
- `enable_prompt_for_ai_agents` — Include prompt for AI agents in review comments (default: `true`)
- `slop_detection.include_all_authors` — Run slop detection for collaborators, members and owners too, not only external authors (default: `false`; GitHub only)
- `early_access` — Enable experimental features (default: `false`)
- `inheritance` — Enable inheritance from parent configuration (default: `false`)

#### 3a. high_level_summary follow-up

If `high_level_summary` is enabled (i.e., the user did **not** select it to disable it — the default is `true`), immediately call AskUserQuestion with the following questions:

- Q1: Custom instructions for high-level summary generation
  - Ask: "Enter custom instructions for how the high-level summary should be generated (leave blank to use default)"
  - Free-text; only write `high_level_summary_instructions` if the user provides a non-empty value
- Q2: Placeholder token for summary insertion
  - Ask: "Change the summary insertion placeholder? (default: `@coderabbitai summary`)"
  - Options: `Keep default (@coderabbitai summary)`, `Change to a custom value`
  - If "Change": ask for the new string; only write `high_level_summary_placeholder` if different from the default
- Q3: Place summary in the walkthrough section instead of the PR description?
  - Ask: "Place the high-level summary inside the walkthrough section? (default: `false`)"
  - Options: `No — keep in PR description (default)`, `Yes — place in walkthrough section`
  - Only write `high_level_summary_in_walkthrough: true` if "Yes" is selected

#### 3b. auto_approvals follow-up (Essentials or above)

**Skip this step entirely if the user answered `Free / Not sure` in step 2 Q3** — in that case leave any existing `auto_approvals` block unchanged (step 1a, item 4) and ask nothing. **Also skip it when the existing `.coderabbit.yaml` explicitly sets `auto_approvals.enabled: false`**: an explicit `false` overrides any parent configuration, so no sub-field would take effect; leave that `false` unchanged and do not ask about the parent configuration. Otherwise, if the user selected `auto_approvals.enabled` in step 3, **or** (update mode) the existing `.coderabbit.yaml` already has `auto_approvals.enabled: true`, **or** automatic approvals are inherited (when `inheritance` is `true` — toggled in step 3 or already present in the existing file — the skill cannot read the parent / organization configuration, so ask: "Does a parent or organization configuration already enable automatic approvals?" Options: `Yes`, `No / not sure`; `Yes` counts as enabled), immediately call AskUserQuestion with the following questions (reference: `references/schema.md#reviewsauto_approvals`). When approvals are only inherited, do not write `auto_approvals.enabled` yourself. **Whenever `inheritance` is `true`** — no matter whether approvals were enabled here, in the existing file, or by the parent — any sub-field left out of this file keeps the parent's value, not the schema default; so Q3 stops being "select = flip from default" and becomes an explicit per-field choice: for each of `approve_on_skipped_review` and `allow_author_approval` that the existing file does not already set, offer the non-default value **and** a `Keep the parent's value` option, and state in the question that an item left unselected is **written as its explicit default** (`approve_on_skipped_review: false` / `allow_author_approval: true`), overriding the parent, while `Keep the parent's value` writes nothing for that field. Write exactly what the user picked. Fields already present in the existing file stay as they are. The same applies to limits: a limit left unset here keeps the inherited one. In update mode skip every question whose field is already set in the existing file and keep those values unchanged; ask only about the risk limits, behaviors, instructions and overrides that are not configured yet. Only write a sub-field when the answer differs from the default / "unset" (except when `inheritance` is `true`, where every Q3 behavior not marked `Keep the parent's value` is written, default or not, see above).

- Q1: Minimum blocking severity
  - Ask: "Which finding severity should be the lowest that blocks automatic approval? (lower severities stay visible as advisory feedback)"
  - Options: `Keep default blocking behavior`, `major`, `critical`
  - Write `auto_approvals.min_blocking_severity` only for `major` / `critical`
- Q2: Maximum merge risk for approval
  - Ask: "Cap automatic approval at a maximum merge risk? (CodeRabbit withholds approval above this level; it never requests changes because of risk alone)"
  - Options: `Leave unset`, `low`, `moderate`, `high` — mention `minimal` and `critical` are also valid if the user wants them
  - Explain `Leave unset`: an omitted limit **inherits** any limit set by a parent / organization configuration (the same holds for the Q3 behaviors — an `approve_on_skipped_review` / `allow_author_approval` left out via `Keep the parent's value` keeps the parent's value, see the inherited-approvals rule above); merge risk is unrestricted only when no configuration source sets one. There is no "none" value, so a user who wants no cap must also check the organization settings; a user who wants a looser cap than the inherited one must set it explicitly here.
  - Write `auto_approvals.max_merge_risk` only when a limit is chosen
- Q3: Other approval behaviors (multiSelect; select = flip from default — except when `inheritance` is `true`: then add a `Keep the parent's value` option per field, say that unselected fields are written as explicit defaults, and follow the inherited-approvals rule above)
  - `approve_on_skipped_review` — Also approve when the whole review is intentionally skipped, e.g. draft PR or file limit (default: `false`)
  - `allow_author_approval` — Let PR authors run `@coderabbitai approve` / `resolve` on their own PRs (default: `true`; select to require another reviewer). Tell the user that `true` here cannot re-enable the permission when a parent / organization configuration sets it to `false` (the skill cannot read that configuration): if authors still cannot approve after this change, the parent configuration must be changed.

Then ask (free text): "Describe what makes a PR more or less risky to merge in this codebase (leave blank to skip)". Write `reviews.merge_risk_instructions` only if non-empty (max 32,000 chars).

**Advanced / Enterprise only:** additionally ask for a maximum security risk (`Leave unset` — same inheritance caveat as Q2 — `low`, `moderate`, `high`; `minimal` / `critical` also valid) → `auto_approvals.max_security_risk`, and for free-text security facts (internet-facing services, tenant isolation, protective controls) → `reviews.security_risk_instructions` (max 3,000 chars). Never write either field for lower plans.

Finally ask: "Add per-team or per-path overrides (withhold approval, or change the risk limits, for matching PRs)?" Options: `No`, `Yes`. If "Yes", collect for each override: a scope — `teams` (GitHub `organization/team-slug`, GitHub only, at most 15 distinct teams in total) **and/or** `paths` (globs in `path_filters` syntax); either one alone is enough, and the user must not be forced to supply both — plus either `enabled: false` or override values for `max_merge_risk` / `max_security_risk` (the latter Advanced or above). When both `teams` and `paths` are given, both must match.

### 4. Call AskUserQuestion — linters & SAST tools

**Immediately after receiving the response above, handle the tools relevant to the languages detected in step 1** (see `references/tools-by-language.md`). All tools are enabled by default, so this step decides config files and opt-outs — not enablement.

Run these sub-steps, each with its own AskUserQuestion call (skip a sub-step when nothing was detected for it):

**4a. Detected tool config files.** For each linter/SAST config file found in step 1, the corresponding CodeRabbit tool picks it up automatically. Call AskUserQuestion (multiSelect) listing each detected config (e.g. `.eslintrc.json → eslint`, `.rubocop.yml → rubocop`): "These linter/SAST configs were detected and will be used by CodeRabbit automatically. Select any tool you want to **disable** instead." Selected tools get `reviews.tools.<key>.enabled: false`; unselected tools stay enabled with their config (write nothing). If a detected config lives at a non-standard path and the tool supports the `config_file` option (`eslint`, `ruff`, `swiftlint`, `golangci-lint`, `detekt`, `pmd`, `semgrep`, `sqlfluff`), offer to pin it via `config_file`.

**4b. Missing configs — config-required tools.** Go through the **group 1 table in `references/tools-by-language.md`** (ast-grep, CircleCI, Clippy, Dotenv Linter, Flake8, OpenGrep, Oxlint, PHPCS, PHPStan, PMD, Prisma Lint, Pylint, Semgrep, Shopify CLI, smarty-lint, SQLFluff, Vale). For each tool whose **trigger file types were detected in step 1** but whose config file is missing, call AskUserQuestion per tool. Examples:
- SQL files detected, no `.sqlfluff` → SQLFluff
- Python detected, no `.flake8` / `.pylintrc` → Flake8 / Pylint
- PHP detected, no `phpstan.neon` / `phpcs.xml` → PHPStan / PHPCS
- `prisma/` detected, no `.prismalintrc*` → Prisma Lint
- Markdown / `.txt` files detected, no Vale config at the repo root (`.vale.ini`, `_vale.ini`, `vale.ini`, `.vale`, `_vale`) → Vale (stays dormant without one; only offer it when the user wants prose style rules)
- Explain the consequence: without a config the tool stays dormant (or, where the group 1 table notes an auto-generated fallback — e.g. SQLFluff, OpenGrep, PMD, smarty-lint — runs on CodeRabbit's fallback defaults instead of your rules).
- Options: `Create a default config file (recommended)`, `Keep as is` (label it "keep auto-generated config" for fallback tools), `Disable the tool in .coderabbit.yaml`
- If "Create": generate a minimal, working default config for that tool (e.g. a `phpstan.neon` with `level` and `paths:` covering the detected source dirs; for `.sqlfluff` ask the SQL dialect — `mysql`, `postgres`, `bigquery`, etc. — or infer it from migration tooling), show it to the user, and write it after confirmation.
- If "Disable": write `reviews.tools.<key>.enabled: false`.

**4b-2. Missing configs — recommended tools.** For group 2 tools with an auto-generated fallback noted in `references/tools-by-language.md` (currently Stylelint and Squawk), when their file types were detected (CSS/SCSS for Stylelint; `.sql` files under migration directories for Squawk) but no config exists, ask whether to commit an explicit config (`.stylelintrc*` / `.squawk.toml`) for deterministic rules, keep the auto-generated default, or disable the tool. Same Create/Keep/Disable handling as 4b. Offer Squawk whenever `.sql` files exist under migration directories, because it runs on those paths regardless of dialect: for Postgres migrations recommend Create or Keep; for any other dialect (MySQL, SQLite, etc.) explain that Squawk would still run its Postgres rules on the fallback config and recommend `Disable` (`reviews.tools.squawk.enabled: false`).

**4c. Default-off tools.** Check `references/tools-by-language.md` for tools that are disabled by default in the current schema. As of the current schema **all tools default to enabled**, so this sub-step is usually a no-op — but if the reference lists any default-off tool relevant to the project, call AskUserQuestion asking whether to enable it, and write `reviews.tools.<key>.enabled: true` only if the user opts in.

### 5. Call AskUserQuestion — select areas for path_instructions

**Immediately after receiving the response above, call AskUserQuestion again. Do not proceed until the user responds.**

Show only areas actually detected in step 1 (multiSelect):
- Each monorepo module (e.g., `api/ (Go)`, `frontend/ (TypeScript/React)`, `backend/ (Ruby/Rails)`)
- DB migration paths (`db/migrate/`, `prisma/migrations/`, etc.)
- SQL files (`**/*.sql`)
- OpenAPI / Swagger spec files
- Markdown / documentation files
- Test directories (`spec/`, `__tests__/`, etc.)
- Other detected patterns (e.g., `*.sh`)

Ask: "Which areas should have specific review instructions? (Select none to skip)"

### 6. Call AskUserQuestion — one area at a time

**For each selected area, call AskUserQuestion separately. Do not batch multiple areas. Wait for each response before moving to the next.**

**DB migrations (`db/migrate/`, `prisma/migrations/`, etc.)** — multiSelect:
- Require rollback path (`down` method or equivalent)
- Warn on operations against large-data tables (downtime risk)
- Check for missing indexes (foreign keys, frequently queried columns)
- Recommend online schema change tools (gh-ost / pt-osc)
- Check for missing NOT NULL constraints or default values

**SQL files (`**/*.sql`)** — multiSelect:
- Performance (full scans, unused indexes)
- SQL injection risk
- Transaction boundary correctness
- Naming convention consistency

**API spec (openapi / swagger)** — ask 2 questions:

Q1 (multiSelect):
- Detect breaking changes (removed fields, type changes, renamed endpoints)
- Response type and status code completeness
- Missing auth/authorization documentation
- Spec compliance

Q2 (single select):
- Auto-generated from code (focus review on code changes)
- Hand-written (review the spec itself thoroughly)

**Frontend module** — multiSelect:
- Accessibility (WCAG 2.1 AA: alt attributes, aria labels, keyboard navigation)
- Bundle size impact (large library imports)
- XSS risks (`dangerouslySetInnerHTML`, etc.)
- React hooks rules, unnecessary re-renders
- SSR / hydration errors (Next.js, etc.)
- Responsive design

**Backend / API server module** — multiSelect:
- Missing auth/authorization checks
- Input validation completeness
- Error response format consistency
- N+1 queries / performance
- Security (injection, SSRF, excessive permissions)
- PII / secrets leaking into logs

**Rails `app/models/`** — multiSelect:
- Validation completeness
- N+1-inducing associations
- Callback side effects
- Scope usage correctness

**Rails `app/controllers/`** — multiSelect:
- Missing auth/authorization `before_action`
- Strong parameters configuration
- Business logic leaking into controllers
- Response format consistency

**Markdown / documentation** — multiSelect:
- Broken links
- Heading hierarchy consistency
- API documentation completeness (all endpoints/parameters documented)
- Writing style and terminology consistency
- Code sample accuracy

**Tests** — multiSelect:
- Meaningful assertions (not just checking shape)
- Over-mocking (tests that don't actually test behavior)
- Edge case and error path coverage
- Test naming convention consistency
- Test independence (no inter-test dependencies)

**Mobile module** — multiSelect:
- Platform guidelines (iOS HIG / Material Design)
- Memory leaks, uncancelled async operations
- Sensitive data local storage
- Offline handling

### 7. Confirm path_instructions content

Generate the `path_instructions` text for each selected area based on the answers above.
**Show the proposed instructions to the user and call AskUserQuestion to confirm before proceeding.**
Apply any requested edits.

### 8. Call AskUserQuestion — path_filters

**Call AskUserQuestion now. Do not proceed until the user responds.**

Present detected build/vendor/lock-file paths as a multiSelect.
Ask: "Confirm paths to exclude from review. Add or remove as needed."

### 9. Call AskUserQuestion — finishing_touches (Essentials or above)

**Skip this step entirely (and do not add any `finishing_touches` YAML) if the user answered `Free / Not sure` in step 2 Q3.** In update mode, keep an existing `finishing_touches` block unchanged (step 1a, item 4). Reference: https://docs.coderabbit.ai/finishing-touches

Call AskUserQuestion: "Configure finishing touches (one-click post-review actions)?" Options: `Yes — configure now`, `No — keep defaults`. If "No", write nothing and go to step 10.

If "Yes", call AskUserQuestion (multiSelect) with the same flip-from-default semantics as step 3. On `Essentials`, offer **only** `autofix`; the other items require Team or above:

- `autofix` — 🪄 Fix comments checkboxes / `@coderabbitai fix comments` (default: **enabled**; select to disable)
- `unit_tests` — Generate unit tests (default: **enabled**; select to disable) — Team or above
- `simplify` — ✨ Simplify code (default: **disabled**; select to enable) — Team or above
- `fix_ci` — Fix failing CI via `@coderabbitai fix-ci` (GitHub / Azure DevOps; default: **enabled**; select to disable) — Team or above
- `resolve_merge_conflict` — `@coderabbitai resolve merge conflict` (GitHub / GitLab; default: **enabled**; select to disable) — Team or above

**Team or above, or Essentials with the open-source exception (step 2 Q3):** then ask: "Add custom finishing-touch recipes? (Essentials public repos and Team: up to 10, Advanced / Enterprise: up to 20; triggered via `@coderabbitai run <recipe name>`)" Options: `Yes`, `No`. Skip this question for every other Essentials repository.
If "Yes", collect for each recipe: `name` (1–100 chars) and `instructions` (1–10,000 chars). Reject additions beyond the plan limit (10 on Team or under the Essentials exception, 20 otherwise; the schema itself caps at 20).

### 10. Call AskUserQuestion — pre_merge_checks (Essentials or above)

**Skip this step entirely (and do not add any `pre_merge_checks` YAML) if the user answered `Free / Not sure` in step 2 Q3.** In update mode, keep an existing `pre_merge_checks` block unchanged (step 1a, item 4). Reference: https://docs.coderabbit.ai/pr-reviews/pre-merge-checks

Call AskUserQuestion: "Configure pre-merge checks (quality gates before merging)?" Options: `Yes — configure now`, `No — keep defaults`. If "No", write nothing and go to step 11.

If "Yes":

1. Call AskUserQuestion (multiSelect): "Which built-in checks do you want to configure (change the `mode`, or add title requirements)?" — `title`, `description`, `issue_assessment`.
2. For each selected check, ask its `mode`: `off`, `warning` (default), `error` (blocks merge when `auto_approvals.enabled` is `true`). Built-in checks have **no `enabled` field** — write `mode` only when it differs from `warning`.
   - For `title`: also ask for optional `requirements` free text (e.g. "imperative verb, under 50 characters"). Write `title.requirements` whenever it is non-empty, **even if `title.mode` stays at the default `warning`** (then write only `requirements`, not `mode`).
3. **Team or above, or Essentials with the open-source exception (step 2 Q3):** ask: "Add custom pre-merge checks? (Essentials public repos and Team: up to 10, Advanced / Enterprise: up to 20; natural-language pass/fail criteria)" Skip this question for every other Essentials repository. If yes, collect for each: `name` (1–50 chars), `instructions` (1–10,000 chars, deterministic pass/fail criteria), `mode` (default `warning`). Reject additions beyond the plan limit (10 on Team or under the Essentials exception, 20 otherwise; the schema itself caps at 50).
4. Ask: "Restrict overriding failed checks to requested reviewers only? (default: no)" — only write `override_requested_reviewers_only: true` if yes.

### 11. Call AskUserQuestion — post_merge_actions (Team or above)

**Skip this step entirely (and do not add any `post_merge_actions` YAML) unless the user answered `Team (or Open source repository)` or `Advanced / Enterprise` in step 2 Q3.** In update mode, keep an existing `post_merge_actions` block unchanged (step 1a, item 4). Reference: `references/schema.md#reviewspost_merge_actions`

Call AskUserQuestion: "Add custom post-merge actions (agentic tasks CodeRabbit runs after a PR is merged, up to 5)?" Options: `No`, `Yes`.
If "Yes", collect for each action: `name` (1–100 chars, unique) and `prompt` (1–10,000 chars, deterministic instructions). Reject additions beyond 5 items. Do not write `enabled: true` (it is the default).

### 12. Validate YAML against schema

Before showing or writing the final YAML, run through this checklist mentally:

1. **No unknown keys** — every field name exists in `references/schema.md` or `references/tools-by-language.md` (schema enforces `additionalProperties: false`)
2. **String length constraints** — `path_instructions[].instructions` ≤ 20,000 chars; `labeling_instructions[].instructions` ≤ 3,000 chars; `merge_risk_instructions` ≤ 32,000 chars; `security_risk_instructions` ≤ 3,000 chars; see `references/schema.md#validation-rules` for the full list (`tone_instructions` was already validated at Q&A input time in step 2)
3. **Array size limits** — `finishing_touches.custom` ≤ 20 items; `pre_merge_checks.custom_checks` ≤ 50 items; `post_merge_actions` ≤ 5 items; `auto_approvals.overrides[].teams` 1–15 items; `linked_repositories` ≤ 20 items (plan limits in `references/schema.md#plan-tiers` are lower — warn when exceeded)
4. **Valid enum values** — `language` is a valid ISO locale; `profile` is `quiet`, `chill`, or `assertive`; `mode` fields use `off`/`warning`/`error`; `scope` fields use `local`/`global`/`auto`; `min_blocking_severity` is `major`/`critical`; `max_merge_risk` / `max_security_risk` use `minimal`/`low`/`moderate`/`high`/`critical`
5. **Required fields present** — each `path_instructions` entry has both `path` and `instructions`; each `labeling_instructions` entry has both `label` and `instructions`; each `finishing_touches.custom` / `pre_merge_checks.custom_checks` entry has `name` and `instructions`; each `post_merge_actions` entry has `name` and `prompt`
5a. **Unique names** — no two entries share the same `name` (exact string match) within `post_merge_actions`, `pre_merge_checks.custom_checks`, or `finishing_touches.custom`; on a duplicate, report it and ask the user to rename before writing
6. **Numeric ranges** — `knowledge_base.learnings.approval_delay` is an integer between 0 and 30
7. **No `enabled` under built-in pre-merge checks** — `pre_merge_checks.title/description/issue_assessment` are controlled via `mode` only
8. **Plan gating (new or changed values only)** — `auto_approvals.max_security_risk` and `security_risk_instructions` only on Advanced / Enterprise; `post_merge_actions` only on Team or above; custom recipes and custom checks only on Team or above or under the Essentials open-source exception (max 10); `auto_approvals.overrides[].enabled` is only ever `false`. Values carried over unchanged from an existing `.coderabbit.yaml` (step 1a, item 4) are exempt from this check, even when another value in the same block changes — never reject or strip them because of the plan answer; only refuse to **add** gated values

**If any check fails:**
- List all validation errors with the specific field path and the violated constraint (e.g., "`path_instructions[0].instructions` exceeds 20,000-character limit")
- Call AskUserQuestion: "Validation found issues with the generated YAML. Would you like to fix them now or continue anyway?"
  - Options: `Fix now (recommended)`, `Continue without fixing — note: CodeRabbit enforces additionalProperties: false at runtime and will reject invalid YAML`
- If the user selects "Fix now": present the corrected version of each affected field/section and regenerate

**If all checks pass:** proceed to show the final YAML to the user as described in the YAML generation rules below.

---

## YAML generation rules (after all questions are answered)

1. **Output only fields the user explicitly requested or confirmed.** If not discussed, omit it.
2. **Never write a field whose value equals the schema default.** Do not "confirm" defaults by writing them. Sole exception: the `inheritance` case in rule 10a.
3. **Only output `reviews.tools` entries produced by step 4** (explicit disables, `config_file` paths, or opt-ins for default-off tools). All tools are on by default — never write `enabled: true` for a tool that is already on by default.
4. **NEVER output any `chat` field** unless the user asked to change it.
5. **Boolean review settings (step 3)**: only write a field if the user explicitly toggled it from its default. Fields left at their default MUST be omitted.
6. **`high_level_summary` string fields**: only write `high_level_summary_instructions` if non-empty; only write `high_level_summary_placeholder` if different from the default `"@coderabbitai summary"`; only write `high_level_summary_in_walkthrough: true` if the user selected "Yes".
7. **Top-level vs `reviews:` placement**:
   - `early_access` and `inheritance` are top-level fields and MUST NOT be placed under `reviews:`.
   - All other review settings from step 3 belong under `reviews:`.
8. Include only the `path_instructions` confirmed in step 7.
9. Include only the `path_filters` confirmed in step 8.
10. **`finishing_touches` / `pre_merge_checks` / `post_merge_actions` (steps 9–11)**: only write when the user's plan allows them (see each step's gate) AND the user chose to configure them; within them, only write values that differ from schema defaults (e.g. `simplify.enabled: true`, a `mode` changed from `warning`, a non-empty `title.requirements`).
10a. **`auto_approvals` (steps 3 and 3b)**: write `auto_approvals.enabled: true` only when toggled; write sub-fields (`min_blocking_severity`, `max_merge_risk`, `max_security_risk`, `approve_on_skipped_review: true`, `allow_author_approval: false`, `overrides`) and `merge_risk_instructions` / `security_risk_instructions` only when the user chose a non-default value in step 3b. **Exception when `inheritance` is `true`** (step 3b, inherited-approvals rule): write `approve_on_skipped_review` and `allow_author_approval` for every field that the existing file does not already set and that the user did not mark `Keep the parent's value`, even when the value equals the schema default (`approve_on_skipped_review: false` / `allow_author_approval: true`), because an omitted field would inherit the parent's value; fields already set in the existing file stay unchanged (rule 11).
11. **Update mode (step 1a)**: apply the migrate/keep/remove decisions from the drift report; never silently drop or rewrite still-valid entries the user chose to keep.
12. **Schema compliance (pre-generation)**:
    - For `reviews.tools`, use only keys listed in `references/tools-by-language.md` — no other tool names are valid.
    - If the user's `tone_instructions` input exceeds 250 characters during the Q&A phase (step 2), warn at that point and ask them to shorten it before proceeding. Step 12 will not re-check this field.
    - If adding a custom array item (`finishing_touches.custom` max 20, `pre_merge_checks.custom_checks` max 50, `post_merge_actions` max 5, or `knowledge_base.linked_repositories` max 20) would exceed its array size limit — or the lower plan limit from `references/schema.md#plan-tiers` — reject the addition and inform the user of the limit.
    - Official schema reference: https://www.coderabbit.ai/integrations/schema.v2.json

Show the final YAML to the user before writing.
- New file: write after showing.
- Existing file: show a diff and ask for confirmation before overwriting.
