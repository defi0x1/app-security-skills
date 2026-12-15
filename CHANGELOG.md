# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.8.0] - 2026-12-15

### Added

- `workflows/launch-check.md`: `/provesec launch check` for builders without a security team. Whole-repo pass over the most common real-world leaks first, then a screenshot-sized scorecard: mechanical grade A to F from verified issues only (partial coverage caps it at B), top 3 fixes in plain language, unknowns, a launch hardening checklist, and a per-commit README badge. Sharing rule: only the first three lines, never details of unfixed issues.
- `references/stacks/`: Supabase (tables without RLS, permissive policies, `user_metadata` escalation, views and `security definer` functions bypassing RLS, service role key exposure, storage, `verify_jwt = false`), Firebase (open and test-mode rules, auth without ownership, user-writable roles, callable functions, Admin credentials), Next.js (secrets in `NEXT_PUBLIC_*`, server-to-client data leaks, server actions without authz, middleware-only auth and CVE-2025-29927, image optimizer proxy, revalidate endpoints). Commands tested on fixtures.

## [0.7.0] - 2026-12-15

### Changed

- Renamed from `appsec` to **provesec**. The command is `/provesec` (personal skill) or `/provesec:provesec` (plugin); saved rounds move to `~/.claude/provesec-reviews/`. Upgrade steps are in the README.
- The repo is now a Claude Code plugin and single-plugin marketplace: the skill moved to `skills/provesec/`, with `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`. Install with `/plugin marketplace add defi0x1/app-security-skills` and `/plugin install provesec@provesec`.
- README rewritten around the positioning: a security reviewer for AI-written code that reports only what it can prove.

## [0.6.0] - 2026-12-15

### Added

- `references/attack-surface.md`: route inventory distilled from OWASP Noir (MIT). Per-framework route patterns (each validated against Noir's fixtures), auth/authz and explicit-public markers, bypass shapes (optional auth, method splits, metadata without a guard, scope and ordering gaps), failure modes, optional Noir usage, and parameter hunting hints. Wired into Phase 0 inventory, Phase 2, the Broken Access Control row and deep-review recon and coverage units.

## [0.5.0] - 2026-12-15

### Security

- The reviewed code is treated as untrusted data (SKILL.md principle 10): review rules and scanner configs are read from the base, never from the MR head; changed scanner configs and inline suppressions trigger a re-run with the base version.
- Code from a diff or MR runs only inside an isolated sandbox; "no network" on the host is no longer considered enough.
- MR scans run on a snapshot of the MR head built with `read-tree`/`checkout-index`, so `export-ignore` cannot hide files.

### Fixed

- Empty `BASE` (no `origin/HEAD`, default branch not `main`) silently produced an empty diff; the target branch is now detected and the review stops instead of continuing with an empty `BASE`.
- File-based scanners and greps scanned the user's checkout instead of the MR head; whole-repo scans had no scanner commands; staged changes were not scanned for secrets.
- Report `head` showed the current branch instead of the MR head.
- Android/iOS manifest and plist greps only looked at the repo root.
- Change-classification greps dropped added/removed lines starting with `-` or `+` (top-level YAML list items); the sensitive-path regex matched substrings such as `border`, `lesson`, `processor`, `oracle`.
- GitLab project path parsing for `ssh://` remotes with a port; multi-MR strategy A missed stranger commits from squash/rebase merges.
- Contradictions resolved: CORS `*` with credentials, missing security headers, login/OTP rate limits, where hardening is reported, classification depth, when the skill asks questions; stale cross-reference in `review-deep.md`.
- Self-review plus deep review no longer collapses into one context: the development session only orchestrates and all judgments come from clean-context subagents; a sequential fallback is reported as "Verification not independent".

### Changed

- Deep review triggers on 3 or more domains (was 2).
- Suppression grep drops `noqa` (lint noise) and adds `gitleaks:allow`, `trivy:ignore`; withdrawn CVE-2022-23529 no longer cited.

## [0.4.1] - 2026-10-19

### Changed

- Usage rewritten as a Goal / Example table; everything after `/appsec` is documented as plain language, not flags.
- README trimmed: removed the comparison table and duplicated principles.
- Removed redundant content across references (duplicate regexes, restated scales, repeated rows) and unsupported claims.
- Change classification simplified: the group is a label only and does not affect review depth, severity or verdict.
- `report-template.md`: classification field renamed to "Result" to avoid clashing with the merge verdict.

### Fixed

- Android/iOS secrets greps never scanned the target files (`--include` combined with explicit paths).
- `jsonwebtoken` fixed version, `arc4random` wrongly listed as weak, Android cleartext and `adb backup` statements, Keychain accessibility advice, Flutter/Dio API names.
- CWE-1426 replaced by CWE-1427 for LLM prompt-input rows; `multi-mr.md` remote parsing for ssh URLs; contradictions in `hunting-method.md`, `review-deep.md` and `web-auth.md`.

### Added

- GraphQL, slowloris/HTTP2 abuse, IaC state files, format-string and native command injection rows; stricter `pull_request_target` / `workflow_run` and IMDS guidance; supply-chain release-age cooldown.

## [0.4.0] - 2026-10-19

### Changed

- Entire skill set translated to English and normalized: one glossary for verdicts, gates, report sections and domain-file section names.
- Trigger phrases in `SKILL.md` and `workflows/review.md` are now English.
- Response language follows the user's language (default English).
- Examples and regexes made vendor-neutral.
- Reads the repo's own `REVIEW.md` / `CLAUDE.md` as review rules; reports every instance of a confirmed pattern under one finding; convergence rules from round 3; report opens with the finding count.

### Added

- Repository scaffolding: README, LICENSE, THIRD_PARTY_NOTICES, CONTRIBUTING, CHANGELOG.

## [0.3.0]

- Initial internal release: single `/appsec` entry point, Security and Code tracks, deep review engine, nine domain playbooks, mobile, LLM/agent/MCP and supply chain references.
