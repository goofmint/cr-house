# CodeRabbit Schema v2 Reference

Source: https://www.coderabbit.ai/integrations/schema.v2.json

## Table of Contents
1. [Top-Level Fields](#top-level-fields)
2. [reviews](#reviews)
3. [reviews.auto_approvals](#reviewsauto_approvals)
4. [reviews.auto_review](#reviewsauto_review)
5. [reviews.path_instructions](#reviewspath_instructions)
6. [reviews.tools](#reviewstools)
7. [reviews.finishing_touches](#reviewsfinishing_touches)
8. [reviews.pre_merge_checks](#reviewspre_merge_checks)
9. [reviews.post_merge_actions](#reviewspost_merge_actions)
10. [chat](#chat)
11. [knowledge_base](#knowledge_base)
12. [code_generation](#code_generation)
13. [issue_enrichment](#issue_enrichment)
14. [Plan Tiers](#plan-tiers)
15. [Validation Rules](#validation-rules)

---

## Top-Level Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `language` | string (ISO code) | `en-US` | Language for review comments. 90+ locales. |
| `tone_instructions` | string (max 250 chars) | — | Custom tone guidance |
| `early_access` | boolean | `false` | Enable experimental features |
| `enable_free_tier` | boolean | `true` | Allow free-tier functionality |
| `inheritance` | boolean | `false` | Enable inheritance from parent configuration |

---

## reviews

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `profile` | `"quiet"` \| `"chill"` \| `"assertive"` | `"chill"` | `quiet` = only the most important feedback; `chill` = balanced; `assertive` = more feedback (may feel nitpicky) |
| `auto_approvals` | object | `{}` | Automatic approvals, risk limits and overrides — see [reviews.auto_approvals](#reviewsauto_approvals) |
| `merge_risk_instructions` | string (max 32,000 chars) | — | Describe what makes a PR more or less risky to merge in this codebase. Used when rating merge risk, which `auto_approvals.max_merge_risk` can limit. |
| `security_risk_instructions` | string (max 3,000 chars) | — | Facts about the system that affect security risk (internet-facing services, tenant isolation, protective controls). Used only for the security architecture risk rating, which `auto_approvals.max_security_risk` can limit. **Advanced plan or above.** |
| `abort_on_close` | boolean | `true` | Stop review if PR closes |
| `disable_cache` | boolean | `false` | Disable caching of code and dependencies; fetch fresh on each run |
| `high_level_summary` | boolean | `true` | Generate change summary |
| `high_level_summary_instructions` | string | — | Customize how the high-level summary is generated |
| `high_level_summary_in_walkthrough` | boolean | `false` | Place summary in walkthrough section |
| `high_level_summary_placeholder` | string | `"@coderabbitai summary"` | Placeholder string where the high-level summary will be inserted |
| `auto_title_placeholder` | string | `"@coderabbitai"` | Keyword in the PR title that triggers title auto-generation |
| `auto_title_instructions` | string | — | Customize how PR titles are auto-generated |
| `review_status` | boolean | `true` | Post review status messages (e.g. when a review is skipped) in the walkthrough |
| `review_info` | boolean | `true` | Post review information such as the configuration used, reviewed commits, and skipped files |
| `review_details` | boolean | `false` | Post review details (ignored files, extra context used, suppressed comments, etc.) |
| `review_progress` | boolean | `true` | On GitHub with CodeRabbit Cloud, report each review as a check run named `CodeRabbit` showing progress and outcome. When disabled, the `CodeRabbit` commit status is posted instead (if `commit_status` is enabled). GitLab, Azure DevOps, Bitbucket and self-hosted always use the commit status. |
| `commit_status` | boolean | `true` | Post a commit status named `CodeRabbit` on the latest commit: pending during review, successful when it ends (including skipped / rate-limited). Used on non-GitHub platforms and on GitHub when `review_progress` is disabled. |
| `collapse_walkthrough` | boolean | `true` | Wrap walkthrough in collapsible section |
| `sequence_diagrams` | boolean | `true` | Generate sequence diagrams |
| `poem` | boolean | `false` | Generate a poem about the changes |
| `in_progress_fortune` | boolean | `true` | Post a fortune message while the review is running |
| `changed_files_summary` | boolean | `true` | Include changed files summary |
| `estimate_code_review_effort` | boolean | `true` | Estimate review effort (1–5) |
| `assess_linked_issues` | boolean | `true` | Evaluate how PR addresses linked issues |
| `related_issues` | boolean | `true` | Surface related open issues |
| `related_prs` | boolean | `true` | Surface related open PRs |
| `suggested_labels` | boolean | `true` | Suggest PR labels |
| `labeling_instructions` | array | `[]` | Define allowed labels and when to suggest them (`label` + `instructions`) |
| `mutually_exclusive_groups` | object | `{}` | Label groups that must not coexist. Example: `{ risk: ['critical', 'high', 'medium', 'low'] }`. Each group needs ≥ 2 labels. |
| `auto_apply_labels` | boolean | `false` | Automatically apply suggested labels |
| `suggested_reviewers` | boolean | `true` | Suggest reviewers |
| `auto_assign_reviewers` | boolean | `false` | Automatically assign suggested reviewers |
| `suggested_reviewers_instructions` | array | `[]` | Map reviewers to PR scenarios. Items: `reviewers` (array of `{handle, type: "user"\|"group"}`) + `instructions` (1–3,000 chars). Team handles are GitHub-only. |
| `path_filters` | string[] | `[]` | Glob patterns; prefix `!` to exclude. Evaluated in order. |
| `fail_commit_status` | boolean | `false` | Report a review that stops because of an error as failed, so a required `CodeRabbit` check blocks merging. When disabled the check ends neutral / the commit status ends successful with the error in its description. Rate-limited reviews never fail. |
| `enable_prompt_for_ai_agents` | boolean | `true` | Include the "🤖 Prompt for Coding Agents" section in inline review comments |
| `slop_detection` | object | `{}` | Anti-slop (GitHub): `enabled` (boolean, default `true`), `include_all_authors` (boolean, default `false` — also run for collaborators, members and owners), `label` (string, min 1 char, applied when the PR is classified as slop). Public repos on all plans; private repos on Essentials and above. |

---

## reviews.auto_approvals

Automatic approvals, risk limits, and per-team / per-path overrides. **Plan requirement:** Essentials or above; `max_security_risk` and `security_risk_instructions` require **Advanced or above**. Limits and disabled overrides also apply to the `@coderabbitai approve` / `@coderabbitai resolve` commands. Missing, failed, disabled or stale required assessments withhold approval — a missing assessment is never treated as low risk. Risk alone never makes CodeRabbit request changes; it only withholds approval.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Request changes for blocking findings. Automatically approve when required threads are resolved, the latest commit is reviewed, pre-merge checks pass, and configured risk limits are satisfied. In GitLab, required discussions must be resolved. |
| `min_blocking_severity` | `"major"` \| `"critical"` | — (unset = default blocking behavior) | Lowest finding severity that can block automatic approval; lower severities stay visible as advisory feedback. Requires `enabled: true`. |
| `approve_on_skipped_review` | boolean | `false` | Allow approval when the entire review is intentionally skipped (draft PR, file limit). Errors and cancelled reviews are excluded. |
| `max_merge_risk` | `"minimal"` \| `"low"` \| `"moderate"` \| `"high"` \| `"critical"` | — (unrestricted unless some config source sets it) | Highest inclusive merge risk that permits approval. A configured limit requires an assessment covering the current commit. |
| `max_security_risk` | `"minimal"` \| `"low"` \| `"moderate"` \| `"high"` \| `"critical"` | — (unrestricted) | Highest inclusive security architecture risk that permits approval. **Advanced or above.** Separate from security finding severity. |
| `allow_author_approval` | boolean | `true` | Allow PR authors to run top-level `@coderabbitai approve` / `@coderabbitai resolve` on their own PRs. When `false`, another reviewer must run them; branch configuration cannot re-enable it. |
| `overrides` | array | — | Disable approvals or override risk limits by author team, changed paths, or both (both must match when both are set). A matching file applies the override to the whole PR. Any matching disabled override wins; otherwise, for each limit, the strictest value among the matching overrides' explicitly set limits applies and **replaces** the global limit for that PR (so an override `high` with a global `moderate` permits `high`); a limit omitted from every matching override inherits the global value. At most 15 distinct teams across all overrides. |
| `overrides[].enabled` | `false` (const) | — | Set to `false` to withhold approval for matching PRs regardless of risk. Omit to use the global setting. Overrides cannot turn on a globally disabled workflow. |
| `overrides[].teams` | string[] (1–15 items) | — | GitHub teams as `organization/team-slug` (pattern `^[A-Za-z0-9][A-Za-z0-9-]*/[A-Za-z0-9][A-Za-z0-9-]*$`). Team overrides apply only on GitHub. |
| `overrides[].paths` | string[] (≥ 1 item, each ≥ 1 char) | — | Repository-relative globs with the same syntax as `path_filters` (including `!` exclusions). Renames match both old and new paths. Omit to match all paths. |
| `overrides[].max_merge_risk` | same enum as above | — | Override the global merge-risk limit for matching PRs |
| `overrides[].max_security_risk` | same enum as above | — | Override the global security-risk limit for matching PRs. **Advanced or above.** |

```yaml
reviews:
  auto_approvals:
    enabled: true
    min_blocking_severity: "major"
    max_merge_risk: "moderate"
    overrides:
      - paths: ["db/migrate/**", "billing/**"]
        enabled: false
      - teams: ["my-org/platform"]
        max_merge_risk: "high"
  merge_risk_instructions: "Database migrations and billing changes are high risk. Docs-only and test-only changes are low risk."
```

---

## reviews.auto_review

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable automatic reviews |
| `auto_incremental_review` | boolean | `true` | Re-review on new pushes |
| `auto_pause_after_reviewed_commits` | integer (≥ 0) | `5` | Pause automatic reviews after this many reviewed commits since the last pause. `0` disables pausing. |
| `ignore_title_keywords` | string[] | `[]` | Skip if PR title contains these (e.g. `["WIP"]`) |
| `labels` | string[] | `[]` | Only review if PR has one of these labels (`!label` = negative match) |
| `base_branches` | string[] | `[]` | Only review PRs targeting these branches (regex) |
| `ignore_usernames` | string[] | `[]` | Skip PRs from these authors |
| `drafts` | boolean | `false` | Review draft PRs |
| `description_keyword` | string | `""` | If `enabled: false` and this is non-empty, review only when this keyword is present in the PR description |

---

## reviews.path_instructions

Array of per-path review instructions. Each item requires `path` and `instructions` (max 20,000 chars).

```yaml
reviews:
  path_instructions:
    - path: "src/api/**"
      instructions: "..."
```

---

## reviews.tools

Each tool: `enabled: boolean`. **All tools default to `enabled: true`** in the current schema. See `tools-by-language.md` for all YAML keys, per-tool defaults, and config-file requirements.

```yaml
reviews:
  tools:
    eslint:
      enabled: true
```

Some tools accept extra options beyond `enabled`:

| Tool | Extra options |
|------|---------------|
| `ast-grep` | `rule_dirs` (string[]), `util_dirs` (string[]), `essential_rules` (boolean, default `true`), `packages` (string[]) |
| `eslint` | `config_file` (string path; when set, used for every file instead of recursive config discovery), `e18e.enabled` (boolean, default `true` — `@e18e/eslint-plugin` modernization / dependency-replacement checks) |
| `ruff` | `config_file` (string path; when set, used for every reviewed file instead of Ruff's closest-config discovery) |
| `languagetool` | `enabled_rules`, `disabled_rules`, `enabled_categories`, `disabled_categories` (string[]), `enabled_only` (boolean), `level` (`"default"` \| `"picky"`) |
| `phpstan` | `level` (`"default"`, `"max"`, `"0"`–`"9"`; `default` = level 3 on `chill`, level 8 on `assertive`; ignored if the config file sets `level:`) — requires a config file (`phpstan.neon`) with `paths:` in the repo root |
| `swiftlint`, `golangci-lint`, `detekt`, `pmd`, `semgrep`, `sqlfluff` | `config_file` (string path to the tool's config file in the repo) |
| `fbinfer` | `enable_java` (boolean, default `false`) |

`github-checks` has only `enabled`.

---

## reviews.finishing_touches

One-click agentic actions that polish PRs after review. **Plan requirements:** `autofix` (Fix comments) requires Essentials or above; `unit_tests`, `simplify`, `fix_ci`, `resolve_merge_conflict`, and `custom` recipes require Team or above (public non-trial Essentials repos get an open-source exception of 10 custom recipes).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `unit_tests.enabled` | boolean | `true` | Generate unit tests for changes in PRs |
| `simplify.enabled` | boolean | `false` | Code simplification (✨ Simplify code checkbox) — **off by default** |
| `autofix.enabled` | boolean | `true` | Fix comments (🪄 checkbox / `@coderabbitai fix comments`; aliases `fix`, `autofix`, `auto-fix`). When disabled, checkboxes are hidden and the command is declined. |
| `fix_ci.enabled` | boolean | `true` | Fix failing CI (`@coderabbitai fix-ci` for a stacked PR, `@coderabbitai fix-ci commit` for a direct commit). GitHub and Azure DevOps. **Team or above.** |
| `resolve_merge_conflict.enabled` | boolean | `true` | Merge-conflict resolver (`@coderabbitai resolve merge conflict`). GitHub and GitLab. **Team or above.** |
| `custom` | array (schema max 20) | `[]` | Custom recipes. Items: `name` (1–100 chars), `instructions` (1–10,000 chars), `enabled` (boolean, default `true`). Trigger with `@coderabbitai run <recipe name>`. Plan limits: Team 10, Advanced / Enterprise 20 (public non-trial Essentials repos get an open-source exception of 10). |

```yaml
reviews:
  finishing_touches:
    simplify:
      enabled: true
    fix_ci:
      enabled: false
    custom:
      - name: "cleanup stale imports"
        instructions: "Remove unused imports from changed files."
```

---

## reviews.pre_merge_checks

Automated validations before merge. Built-in checks are controlled by `mode` only (there is **no `enabled` field**). **Plan requirements:** built-in checks require Essentials or above; `custom_checks` require Team or above (plan limits: Team 10, Advanced / Enterprise 20; public non-trial Essentials repos get an open-source exception of 10).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `override_requested_reviewers_only` | boolean | `false` | The PR author cannot override failing checks; eligible actors are requested reviewers and, on GitHub, members of requested reviewer teams or submitted reviewers with OWNER / MEMBER / COLLABORATOR association |
| `title.mode` | `"off"` \| `"warning"` \| `"error"` | `"warning"` | PR title check |
| `title.requirements` | string | `""` | Describe title requirements (e.g. "concise, under 50 characters") |
| `description.mode` | `"off"` \| `"warning"` \| `"error"` | `"warning"` | PR description check |
| `issue_assessment.mode` | `"off"` \| `"warning"` \| `"error"` | `"warning"` | Linked issue assessment check |
| `custom_checks` | array (schema max 50) | `[]` | Custom checks. Items: `name` (1–50 chars), `instructions` (1–10,000 chars, deterministic pass/fail criteria), `mode` (default `"warning"`). |

`mode` semantics: `off` disables the check; `warning` posts a non-blocking warning; `error` requires resolution before merging (blocks the PR when `auto_approvals.enabled` is `true`).

```yaml
reviews:
  pre_merge_checks:
    title:
      mode: "warning"
      requirements: "Start with an imperative verb; keep under 50 characters."
    custom_checks:
      - name: "No TODO comments"
        instructions: "Fail if any TODO comments are found in the diff."
        mode: "warning"
```

---

## reviews.post_merge_actions

Custom actions that run after a PR is merged. **Plan requirement:** Team or above.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `post_merge_actions` | array (max 5) | `[]` | Items: `name` (1–100 chars, unique), `prompt` (1–10,000 chars, deterministic instructions), `enabled` (boolean, default `true`) |

```yaml
reviews:
  post_merge_actions:
    - name: "Update changelog"
      prompt: "Append a one-line entry describing this merged PR to CHANGELOG.md under Unreleased."
```

---

## chat

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `art` | boolean | `true` | Generate art in chat responses |
| `auto_reply` | boolean | `true` | Reply without `@coderabbitai` mention |
| `allow_non_org_members` | boolean | `true` | Allow non-organization members to interact with CodeRabbit in comment chat (GitHub org repos) |
| `integrations.jira.usage` | `"auto"` \| `"enabled"` \| `"disabled"` | `"auto"` | Jira issue creation (`auto` disables for public repos) |
| `integrations.jira.issue_template` | string (max 3,000 chars) | `""` | Structure for the description of Jira issues created from chat — headings one per line (e.g. `## Goal`, `## Description`, `## Acceptance Criteria`). Empty lets CodeRabbit choose. |
| `integrations.linear.usage` | `"auto"` \| `"enabled"` \| `"disabled"` | `"auto"` | Linear issue creation (`auto` disables for public repos) |

---

## knowledge_base

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `opt_out` | boolean | `false` | Disable knowledge base features that require data retention. Stops new Learnings and stops existing ones from being used; when set in repository / central YAML on GitHub Cloud, stored Learnings are permanently erased after the next default-branch merge. |
| `automatic_linking_mode` | `"auto"` \| `"enabled"` \| `"disabled"` | `"disabled"` | Automatic repository linking. `auto`: private repos may link to public or private repos, public repos only to public ones. `enabled`: any eligible org repository. `disabled`: no automatic links (manual `linked_repositories` unaffected). Team or above. |
| `code_guidelines.enabled` | boolean | `true` | Apply organizational coding standards |
| `code_guidelines.filePatterns` | array | `[]` | Guideline file patterns. Items are strings (e.g. `**/AGENTS.md`, or `repo:path` / `owner/repo:path` to read from another repository's default branch) or objects `{files, applyTo}` (both required; comma-separated globs). Defaults include `**/.cursorrules`, `.github/copilot-instructions.md`, `.github/instructions/**/*.instructions.md`, `**/CLAUDE.md`, `**/.claude/rules/**/*.md`, `**/GEMINI.md`, `.gemini/styleguide.md`, `**/.cursor/rules/*`, `**/.cursor/BUGBOT.md`, `**/.windsurfrules`, `**/.clinerules/*`, `**/.rules/*`, `**/AGENT.md`, `**/AGENTS.md`, `**/REVIEW.md`, `**/.greptile/rules.md`. |
| `learnings.scope` | `"local"` \| `"global"` \| `"auto"` | `"auto"` | Scope of saved learnings |
| `learnings.approval_delay` | integer (0–30) | `0` | Days admins have to approve/reject a learning before it auto-applies. `0` = apply immediately. |
| `issues.scope` | `"local"` \| `"global"` \| `"auto"` | `"auto"` | Issues to include as context |
| `pull_requests.scope` | `"local"` \| `"global"` \| `"auto"` | `"auto"` | PRs to include as context |
| `web_search.enabled` | boolean | `true` | Enable web search for context |
| `mcp.usage` | `"auto"` \| `"enabled"` \| `"disabled"` | `"auto"` | Use MCP servers as a knowledge source (`auto` disables for public repos) |
| `mcp.disabled_servers` | string[] | — | MCP server labels to exclude (case-insensitive) |
| `jira.usage` / `jira.project_keys` | enum / string[] | `"auto"` / `[]` | Jira knowledge source and project keys |
| `jira.excluded_project_keys` | string[] | `[]` | Jira projects never used as context, regardless of allowlists (workspace-level security policy; exclusions always win) |
| `linear.usage` / `linear.team_keys` | enum / string[] | `"auto"` / `[]` | Linear knowledge source and team keys |
| `linked_repositories` | array (schema max 20) | `[]` | External repositories to include as review context. Plan limits: Essentials 1, Team 5, Advanced 10, Enterprise 20. |
| `linked_repositories[].repository` | string | — | Repository in `owner/repo` format (GitLab subgroups supported: `group/subgroup/repo`; Azure DevOps: `My Project/repo`) |
| `linked_repositories[].instructions` | string (max 2,000 chars) | `""` | What the linked repo contains / how to use it as context |

---

## code_generation

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `unit_tests.path_instructions` | array | `[]` | Per-path unit test guidelines (`path` + `instructions`, max 20,000 chars) |

```yaml
code_generation:
  unit_tests:
    path_instructions:
      - path: "src/**"
        instructions: "..."
```

---

## issue_enrichment

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auto_enrich.enabled` | boolean | `false` | Automatically analyze and enrich issues with context (related code, potential solutions, complexity) |
| `planning.enabled` | boolean | `true` | Generate implementation plans for issues (early preview; Team or above) |
| `planning.auto_planning.enabled` | boolean | `true` | Trigger issue planning based on labels |
| `planning.auto_planning.labels` | string[] | `[]` | Labels that trigger auto planning. `!label` = negative match. |
| `labeling.labeling_instructions` | array | `[]` | Issue labels to suggest (`label` + `instructions`, max 3,000 chars) |
| `labeling.auto_apply_labels` | boolean | `false` | Auto-apply suggested labels to issues |

---

## Plan Tiers

Source: https://docs.coderabbit.ai/management/plans. Current paid plans are **Essentials** (previously called Pro), **Team** (previously called Pro+), **Advanced** (new tier) and **Enterprise**; Free and Open source tiers also exist (Open source repositories receive Team features).

| Feature | Essentials | Team | Advanced | Enterprise |
|---------|-----------|------|----------|------------|
| Fix comments (`finishing_touches.autofix`) | ✓ | ✓ | ✓ | ✓ |
| Unit tests, simplify, fix CI, resolve merge conflicts | — | ✓ | ✓ | ✓ |
| Custom finishing-touch recipes | 0 (public non-trial repos: 10) | 10 | 20 | 20 |
| Built-in pre-merge checks | ✓ | ✓ | ✓ | ✓ |
| Custom pre-merge checks | 0 (public non-trial repos: 10) | 10 | 20 | 20 |
| Post-merge actions | — | ✓ | ✓ | ✓ |
| Automatic approvals, merge risk limit | ✓ | ✓ | ✓ | ✓ |
| Security risk limit / `security_risk_instructions` | — | — | ✓ | ✓ |
| Linked repositories | 1 | 5 | 10 | 20 |
| Automatic repository linking | — | ✓ | ✓ | ✓ |

---

## Validation Rules

These rules derive from the schema's `additionalProperties: false` constraints and field-level restrictions. Always verify generated YAML against these before writing.

### Structural Constraints

- `additionalProperties: false` is enforced at every level — any key not defined in the schema causes validation failure.
- Only keys documented in this file and `tools-by-language.md` are valid.
- Built-in `pre_merge_checks` (title/description/issue_assessment) have **no `enabled` field** — use `mode: "off"` to disable.
- `reviews.auto_approvals.overrides[].enabled` accepts only `false`.

### String Length Limits

| Field | Limit |
|-------|-------|
| `tone_instructions` | max 250 characters |
| `reviews.merge_risk_instructions` | max 32,000 characters |
| `reviews.security_risk_instructions` | max 3,000 characters |
| `reviews.path_instructions[].instructions` | max 20,000 characters |
| `reviews.labeling_instructions[].instructions` | max 3,000 characters |
| `reviews.suggested_reviewers_instructions[].instructions` | 1–3,000 characters |
| `reviews.slop_detection.label` | min 1 character |
| `reviews.finishing_touches.custom[].name` | 1–100 characters |
| `reviews.finishing_touches.custom[].instructions` | 1–10,000 characters |
| `reviews.pre_merge_checks.custom_checks[].name` | 1–50 characters |
| `reviews.pre_merge_checks.custom_checks[].instructions` | 1–10,000 characters |
| `reviews.post_merge_actions[].name` | 1–100 characters |
| `reviews.post_merge_actions[].prompt` | 1–10,000 characters |
| `reviews.auto_approvals.overrides[].paths[]` | min 1 character |
| `chat.integrations.jira.issue_template` | max 3,000 characters |
| `knowledge_base.linked_repositories[].instructions` | max 2,000 characters |
| `code_generation.unit_tests.path_instructions[].instructions` | max 20,000 characters |
| `issue_enrichment.labeling.labeling_instructions[].instructions` | max 3,000 characters |

### Array Size Limits

| Field | Limit |
|-------|-------|
| `reviews.finishing_touches.custom` | max 20 (plan limit: Team 10, Advanced / Enterprise 20) |
| `reviews.pre_merge_checks.custom_checks` | max 50 (plan limit: Team 10, Advanced / Enterprise 20) |
| `reviews.post_merge_actions` | max 5 |
| `reviews.auto_approvals.overrides[].teams` | 1–15 items (and at most 15 distinct teams across all overrides) |
| `reviews.auto_approvals.overrides[].paths` | min 1 item |
| `knowledge_base.linked_repositories` | max 20 (plan limit: Essentials 1, Team 5, Advanced 10, Enterprise 20) |
| `reviews.mutually_exclusive_groups.<group>` | min 2 items |

### Enum Constraints

| Field | Valid Values |
|-------|-------------|
| `language` | ISO locale codes (e.g., `en-US`, `ja`, `zh-CN`, `ko`, `fr`, `de`) |
| `reviews.profile` | `"quiet"` \| `"chill"` \| `"assertive"` |
| `reviews.auto_approvals.min_blocking_severity` | `"major"` \| `"critical"` |
| `reviews.auto_approvals.max_merge_risk`, `.max_security_risk`, `.overrides[].max_merge_risk`, `.overrides[].max_security_risk` | `"minimal"` \| `"low"` \| `"moderate"` \| `"high"` \| `"critical"` |
| `reviews.pre_merge_checks.title.mode`, `.description.mode`, `.issue_assessment.mode`, `.custom_checks[].mode` | `"off"` \| `"warning"` \| `"error"` |
| `scope` fields (`learnings.scope`, `issues.scope`, `pull_requests.scope`) | `"local"` \| `"global"` \| `"auto"` |
| `chat.integrations.jira.usage`, `chat.integrations.linear.usage`, `knowledge_base.mcp.usage`, `knowledge_base.jira.usage`, `knowledge_base.linear.usage`, `knowledge_base.automatic_linking_mode` | `"auto"` \| `"enabled"` \| `"disabled"` |
| `reviews.suggested_reviewers_instructions[].reviewers[].type` | `"user"` \| `"group"` |
| `reviews.tools.languagetool.level` | `"default"` \| `"picky"` |
| `reviews.tools.phpstan.level` | `"default"`, `"max"`, `"0"`–`"9"` |

### Pattern Constraints

| Field | Pattern |
|-------|---------|
| `reviews.auto_approvals.overrides[].teams[]` | `organization/team-slug` — `^[A-Za-z0-9][A-Za-z0-9-]*/[A-Za-z0-9][A-Za-z0-9-]*$` |
| `knowledge_base.linked_repositories[].repository` | `owner/repo` (nested groups allowed; letters, digits, `_ . -` and spaces) |

### Numeric Ranges

| Field | Range |
|-------|-------|
| `knowledge_base.learnings.approval_delay` | 0–30 (integer) |
| `reviews.auto_review.auto_pause_after_reviewed_commits` | ≥ 0 (integer) |

### Required Fields

| Array | Required Fields per Item |
|-------|--------------------------|
| `reviews.path_instructions` | `path` and `instructions` |
| `reviews.labeling_instructions` | `label` and `instructions` |
| `reviews.suggested_reviewers_instructions` | `reviewers` (each with `handle`) and `instructions` |
| `reviews.finishing_touches.custom` | `name` and `instructions` (min length 1) |
| `reviews.pre_merge_checks.custom_checks` | `name` and `instructions` (min length 1); `name` must be unique within the array (exact string match) |
| `reviews.post_merge_actions` | `name` and `prompt` (min length 1); `name` must be unique within the array (exact string match) |
| `reviews.auto_approvals.overrides` | none required by schema — `teams` / `paths` scope the override (omit both to match every PR); `enabled: false` or a risk limit gives it an effect |
| `knowledge_base.code_guidelines.filePatterns` (object form) | `files` and `applyTo` |
| `code_generation.unit_tests.path_instructions` | `path` and `instructions` |
| `issue_enrichment.labeling.labeling_instructions` | `label` and `instructions` |
