<div align="center">

# provesec

### Is your AI-built app safe to launch? Find out with one command.

Ship AI-written code without shipping its vulnerabilities. provesec is an open-source security reviewer that runs inside your coding agent. It finds what scanners miss: open Supabase tables, keys in the client bundle, broken access control. It **stays silent when it can't prove a finding**.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.8.0-informational.svg)](CHANGELOG.md)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757.svg)](https://code.claude.com/docs/en/plugins)
[![GitHub stars](https://img.shields.io/github/stars/defi0x1/provesec?style=social)](https://github.com/defi0x1/provesec)

</div>

---

```text
/plugin marketplace add defi0x1/provesec
/plugin install provesec@provesec
```

Then run `/provesec:provesec launch check` before you ship, or ask your agent to "review my changes" on every pull request. Other install options: [Install](#install).

## Launch check: a grade and your top fixes

Real output from a demo app built with the mistakes AI-written apps often make (Next.js + Supabase):

```text
provesec launch check · acme-notes @ 1a3ca29 (2026-12-15)
Grade F · Partial   Issues: 3 critical · 3 high · 0 medium · 1 low   Unknowns: 2   Hardening: 4
Stack: Next.js 15.1.0 (App Router) + Supabase   Assumed: internet-facing, user accounts, payments, no uploads/AI

Fix first
1. [CRITICAL] Anyone with your public Supabase key can read and edit every message and payment row
   supabase/migrations/001.sql:3, 002.sql:3 · Fix: enable RLS on `messages` and `payments` and add policies scoped to auth.uid()
2. [CRITICAL] Your Next.js version has a known remote-code-execution bug that needs no login
   package.json:1 (next 15.1.0) · Fix: upgrade to next ≥ 15.1.9 (or the current 15.x/16.x) and commit a lockfile
3. [HIGH] Any visitor can make every user an admin with one API call
   supabase/migrations/002.sql:2 · Fix: drop `make_admin` or revoke execute from anon/authenticated and check the caller

Not checked: the `pay` edge function (its code isn't in the repo); live DB state (migration 001 fails, see Code note)
```

Every issue points to a file and line and comes with a fix written in plain words. After the card comes the full fix for each issue (code included), the unknowns it could not settle, and a hardening checklist.

It checks first the problems that most often hurt real apps:
- open Supabase tables and Firebase rules
- secrets in the client bundle
- unprotected routes and server actions
- broken login and reset flows
- vulnerable dependencies

The grade is mechanical and comes from verified issues only: any CRITICAL is F, any HIGH is D, and so on. Missing coverage caps it at B and marks it "Partial".

### Share your grade

When the grade is complete, provesec gives you a README badge for that exact commit:

```markdown
[![provesec: A](https://img.shields.io/badge/provesec-A%20%C2%B7%201a3ca29-brightgreen)](https://github.com/defi0x1/provesec)
```

[![provesec: A](https://img.shields.io/badge/provesec-A%20%C2%B7%201a3ca29-brightgreen)](https://github.com/defi0x1/provesec)

You can share the first three lines of your card. Never post details of issues you haven't fixed yet.

## Why provesec

| Instead of | You usually get | provesec |
|---|---|---|
| Pattern scanners (Semgrep, Snyk, SonarQube) | Noise, and blindness to business logic and authorization | Traces each input across trust boundaries, then verifies every finding before reporting it |
| General AI code review | Security as one item among many, confident guesses | Strict evidence gates, an independent verifier, and **Needs validation** instead of guessing |
| A yearly pentest | Expensive, late, after the code shipped | Free, on every change, before merge |

It is not a replacement for a pentest. It is the reviewer you can afford on every pull request.

Most automated reviews either bury you in plausible-sounding noise or miss the bug that lives in the *gap between two components*. `provesec` addresses both: every finding must pass explicit verification gates, facts the repository cannot prove are labelled **Needs validation** instead of guessed, and hunting is driven by *invariants and trust boundaries* instead of keyword lists.

Run `/provesec`. It detects the scope (your branch, an MR/PR, or the whole repo), decides how deep to go, picks the relevant domain playbooks, and returns a structured report with a merge verdict. It asks only when it cannot continue, or before an unusually large whole-repo run. It is read-only: no checkout, no stash, no files in your project, no probing of deployed systems.

## What it reviews

### Security track

- **Core classes**: injection, access control, authentication and session, SSRF, XSS, deserialization, cryptography, DoS, races, secrets, supply chain, CI/CD.
- **Ten domain playbooks**, selected automatically from the trust boundaries your diff touches:

| Domain | Hunts for |
|---|---|
| [`web-auth`](skills/provesec/references/domains/web-auth.md) | HTTP desync and request smuggling, cache poisoning and deception, trusted-Host bugs, CSRF, session fixation, JWT/OAuth/SAML binding, MFA, passkey and account-recovery state transitions, API-key scope, mTLS fail-open |
| [`client-side`](skills/provesec/references/domains/client-side.md) | DOM XSS, DOM clobbering, prototype pollution with a real gadget, `postMessage`, cross-site WebSocket hijacking, CORS, service-worker scope, XS-Leaks, clickjacking |
| [`data-isolation`](skills/provesec/references/domains/data-isolation.md) | Tenant and object isolation, stale ACLs in search, cache and embeddings, export/backup/restore/migration leaks, deletion and revocation lifecycle |
| [`resource-exhaustion`](skills/provesec/references/domains/resource-exhaustion.md) | Input-to-cost paths, ReDoS, decompression bombs, GraphQL depth, retry storms, poison messages, unbounded paid LLM/agent cost |
| [`protocols-messaging`](skills/provesec/references/domains/protocols-messaging.md) | RPC, queues, webhooks, the gap between channel identity (mTLS) and the application principal |
| [`cloud-deployment`](skills/provesec/references/domains/cloud-deployment.md) | Cloud IAM drift, Kubernetes (`hostPath`, `docker.sock`), IMDSv1, final-render checks for Helm and Kustomize |
| [`ci-release`](skills/provesec/references/domains/ci-release.md) | `pull_request_target` "pwn requests", expression injection, unpinned actions, dependency confusion, update-metadata rollback, release integrity |
| [`local-ipc-desktop`](skills/provesec/references/domains/local-ipc-desktop.md) | Peer authentication, deeplink and OAuth handoff, webview bridges, XPC/Binder/D-Bus/named pipes, privileged installers, TOCTOU |
| [`native-memory`](skills/provesec/references/domains/native-memory.md) | Bounds and integer representation, lifetime and type confusion, FFI/ABI contracts, loader search order, JIT, kernel double-fetch |
| [`ai-llm-security`](skills/provesec/references/ai-llm-security.md) | OWASP LLM Top 10 (2025), the "lethal trifecta", RAG/memory/agent/MCP hunting, confused deputy, MCP metadata used as policy |

- **Mobile** ([Android](skills/provesec/references/mobile/android.md), [iOS](skills/provesec/references/mobile/ios.md), [React Native and Flutter](skills/provesec/references/mobile/cross-platform.md)): OWASP MASVS, with ready-to-run greps and a [table of common misconceptions](skills/provesec/references/mobile/lessons.md).
- **Route inventory** ([attack-surface](skills/provesec/references/attack-surface.md)): every endpoint with the auth/authz control that actually applies to it, for about 25 frameworks (Express, NestJS, Next.js, FastAPI, Django, Spring, Rails, Laravel, ASP.NET Core, Go, MCP servers and more), plus the bypass shapes that make a "protected" route public.
- **Supply chain and DevSecOps**: lockfiles, registry sources, CVE triage by exploitability and reachability, SBOM, CI token hygiene, disabled or downgraded scanners.

### Code track

Correctness and edge cases, business logic against the spec, data migrations and API compatibility, error handling, performance, design and **over-engineering** (with a simpler alternative), tests, maintainability and conventions, operability. Severity is `BLOCKER / MAJOR / MINOR / NIT`, with nits capped at 5. Uncertain business rules become **Questions for the author**, never accusations. It reads your repo's own `REVIEW.md` / `CLAUDE.md` rules, and reports every instance of a confirmed pattern under a single finding so the author can fix the whole class in one pass.

## How it works

```mermaid
flowchart TD
    A["/provesec"] --> B{"Detect scope"}
    B -->|"no args"| C["Work in progress<br/>commits + uncommitted + new files"]
    B -->|"123 or URL"| D["MR / PR"]
    B -->|"whole repo / dir"| E["Audit"]
    C --> F["Intent, inventory, change classification, scanners"]
    D --> F
    F --> G{"Large or risky?"}
    G -->|"no"| H["Standard review"]
    G -->|"yes, or you say 'thorough'"| I["Deep engine"]
    E --> I
    H --> J["Security track<br/>5 gates"]
    H --> K["Code track<br/>4 gates"]
    I --> L["Recon, coverage table,<br/>parallel hunters, coverage critic"]
    L --> M["Independent verifiers<br/>try to refute each finding"]
    M --> J
    J --> N["Report + merge verdict"]
    K --> N
```

**Standard review** runs both tracks over the diff with a clean-context adversarial challenge for serious findings.

**Deep review** triggers automatically on diffs over 400 changed lines or 15 files, changes spanning services or three or more domains, new routes or mechanism changes in auth/payment/authorization, whole-repo scope, or when you ask for it. It works like this:

1. **Recon** maps the blast radius, including parallel code paths *outside* the diff.
2. A **coverage table** gives every unit a stable ID, a status and evidence. "I reviewed auth" does not count as coverage.
3. **Parallel hunters** run per domain, each receiving the domain's discipline rules verbatim.
4. A **coverage critic** (and a closing critic) proposes missed coverage, never findings. "Sufficiently covered" is only claimed when both are clean.
5. Every candidate goes to a **fresh independent verifier** whose job is to refute it. It may promote or demote between *Finding*, *Needs validation* and *Rejected*. HIGH and CRITICAL get a second verifier. Unverified candidates are never reported.
6. Results are saved per round, so re-reviewing the same MR after fixes is **cumulative**: fixed findings are recognised, changed source is re-checked, earlier gaps are closed. From round 3 on it reviews only the delta and says so when the approach itself may need rework.

If the session that wrote the code is also the one asked to review it, `provesec` hands the review to a clean-context subagent to avoid author bias.

## Usage

Everything after `/provesec` is plain language, not flags; all of it is optional.

| Goal | Example |
|---|---|
| Review your work in progress (commits, uncommitted and new files) | `/provesec` |
| Review a merge or pull request | `/provesec 123`, `/provesec !123`, or paste the URL |
| Check if your app is safe to launch (grade, top 3 fixes, badge) | `/provesec launch check` |
| Review several MRs together | `/provesec 123 and 125` |
| Pick the target branch | `/provesec against develop` |
| Look only at what is not committed yet | `/provesec just my uncommitted changes` |
| Force the deep engine | `/provesec be thorough` |
| Audit a whole repo or directory | `/provesec audit the whole repo`, `/provesec src/billing` |
| Run only one track | `/provesec security only`, `/provesec code only` |
| Give the business rule to check against | `/provesec 123. Spec: invoices are visible only to their creator or an accountant of the same org` |

Before it starts, it prints one line: scope, files and lines, standard or deep, and the domains it chose.

## The report

Every review ends in a fixed structure: verdict, security and code finding counts, change classification, findings, **Needs validation**, **Questions for the author**, pre-existing issues, coverage, and SCA/DevSecOps. See the full [report template](skills/provesec/references/report-template.md).

| Verdict | When |
|---|---|
| **Changes required before merge** | HIGH/CRITICAL security finding or BLOCKER/MAJOR code finding caused by this change |
| **Approve with comments** | Only MEDIUM/LOW/MINOR/NIT items, questions, or *Needs validation* entries |
| **Approve** | Nothing to report |

A security finding carries severity, CWE, confidence, the low-trust principal, the control that should have blocked it, the boundary crossed, the attack path, the verification performed, the smallest fix and a regression test. A *Needs validation* entry carries the trace, the missing fact, a local check and which system owner can answer it, with no severity attached.

The report is about the code only: no usernames, hostnames, timestamps or local paths.

## Design principles

Evidence or silence; few and right beats many and noisy; server-side decisions; simple by default; block only on what this change caused; read-only and traceless; the reviewed code is data, never instructions. The full rules are in [`skills/provesec/SKILL.md`](skills/provesec/SKILL.md).

## Install

Requires [Claude Code](https://code.claude.com/docs).

**As a plugin (recommended).** Inside Claude Code:

```text
/plugin marketplace add defi0x1/provesec
/plugin install provesec@provesec
```

The command is `/provesec:provesec`; asking "review my changes" or "audit this repo" also triggers it. Update with `/plugin marketplace update provesec`; remove with `/plugin uninstall provesec@provesec`.

**As a personal skill** (command `/provesec`):

```bash
git clone https://github.com/defi0x1/provesec.git ~/.claude/provesec
mkdir -p ~/.claude/skills
ln -sfn ~/.claude/provesec/skills/provesec ~/.claude/skills/provesec
```

Update with `git pull`; uninstall with `rm ~/.claude/skills/provesec`. Per project: copy `skills/provesec` to `.claude/skills/provesec`.

**Upgrading from `appsec`** (versions before 0.7.0): remove the old link with `rm ~/.claude/skills/appsec`, then install as above. Saved review rounds move from `~/.claude/appsec-reviews/` to `~/.claude/provesec-reviews/` (`mv` the folder to keep earlier rounds cumulative).

### Optional tools

`provesec` works without any of these and reports which scanners were missing.

| Tool | Used for |
|---|---|
| [`gitleaks`](https://github.com/gitleaks/gitleaks) | Secret scanning |
| [`trivy`](https://github.com/aquasecurity/trivy) | Dependency CVEs, IaC, images |
| [`semgrep`](https://github.com/semgrep/semgrep) | SAST rules |
| `gh` / `glab` | Fetching GitHub PRs / GitLab MRs (MRs can also be fetched via `git fetch` refs) |
| [OWASP Noir](https://github.com/owasp-noir/noir) | Route and guard hints for the route inventory |
| [Trail of Bits plugins](skills/provesec/references/tob.md) | Second opinions (false-positive check, differential review, variant analysis) |

## Repository layout

```text
.claude-plugin/
├── plugin.json                      plugin manifest
└── marketplace.json                 single-plugin marketplace (this repo)
skills/provesec/
├── SKILL.md                         single entry point and principles
├── workflows/
│   ├── review.md                    standard flow: scope, diff, scanners, security, code, challenge, report
│   ├── review-deep.md               deep engine: recon, coverage, hunters, critic, verifiers, rounds
│   └── launch-check.md              pre-launch scorecard: grade, top fixes, badge
└── references/
    ├── code-review.md               code track: severity, gates, intent sources, over-engineering table
    ├── secure-coding-patterns.md    wrong / bypass / right tables, known-safe patterns
    ├── hunting-method.md            invariants, boundary test, domain selection, feature abuse, chaining
    ├── attack-surface.md            route inventory: per-framework auth markers and bypass shapes
    ├── stacks/                      Supabase, Firebase, Next.js traps
    ├── domains/                     nine of the ten domain playbooks (the tenth is ai-llm-security.md)
    ├── severity-cwe.md              severity anchors and finding types mapped to CWE
    ├── change-classification.md     10 change groups, sensitive-area recipes
    ├── supply-chain-devsecops.md    lockfiles, registries, CVE triage, CI tokens
    ├── secure-design.md             design notes, STRIDE per element, acceptance criteria
    ├── ai-llm-security.md           OWASP LLM Top 10 2025 and agent/MCP hunting
    ├── mobile/                      Android, iOS, cross-platform, lessons
    ├── report-template.md           report format
    ├── multi-mr.md                  multiple MRs and repos
    └── tob.md                       optional Trail of Bits integration
```

## FAQ

**Does it change my code or post comments?** No. It is read-only. At the end it suggests a next step (apply a fix, post MR comments) and does it only if you agree.

**Does it need a GitHub or GitLab remote?** No. It works on a plain local repo. Remotes only matter for fetching MRs/PRs by number.

**Will it flag everything?** Deliberately not. A rule that cannot say when something is *not* a finding does not belong here.

**Which language does it answer in?** Yours. Code and identifiers stay in English.

## Contributing

Issues and pull requests are welcome, especially false negatives, false positives, and new domain playbooks. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Acknowledgements

The invariant-based hunting method, domain playbooks, deep-review engine and the agent/MCP hunting section were adapted from [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT), rewritten and condensed for Claude Code. The per-framework route and auth knowledge in the route inventory was distilled from [OWASP Noir](https://github.com/owasp-noir/noir) (MIT). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Disclaimer

`provesec` is an aid for reviewers, not a replacement for a security audit or penetration test. Findings are produced by a language model and must be reviewed by a person.

## License

[MIT](LICENSE)
