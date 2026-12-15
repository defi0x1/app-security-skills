<div align="center">

# provesec

### Is your AI-built app safe to launch? Find out with one command.

provesec is an open-source security reviewer for Claude Code. It finds the holes scanners miss, like broken access control, and the mistakes that sink AI-built apps, like open Supabase tables. **It never reports a guess as a finding.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.8.0-informational.svg)](CHANGELOG.md)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757.svg)](https://code.claude.com/docs/en/plugins)

</div>

---

## Get started in 30 seconds

**1. Install.** Paste these two lines into Claude Code:

```text
/plugin marketplace add defi0x1/provesec
/plugin install provesec@provesec
```

**2. Run it.** Open your project in Claude Code and type:

```text
/provesec:provesec launch check
```

Or just ask: *"is my app safe to launch?"*

## What you get

A grade, and the three things to fix first. This is real output from a demo app that has the mistakes AI-built apps often make (trimmed):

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

Not checked: the `pay` edge function (its code isn't in the repo)
```

Below the card, you get the exact fix for each issue (with code), the questions it could not answer from the code, and a short checklist of extra hardening.

**What it checks first:** open Supabase tables and Firebase rules, secrets that reach the browser, pages and API routes anyone can call, broken login and password reset, and outdated packages with known holes.

**How the grade works:**
- **F**: at least one critical issue. **D**: at least one high. **C**: at least one medium. **B**: only low issues, or several hardening gaps. **A**: no issues.
- Only proven issues count. Things it could not prove are listed as *Unknowns* and do not change the grade.
- If some checks could not run, the card says **Partial** and the grade can be no better than B.

## Share your grade

When the grade is complete (not Partial), provesec gives you a badge for your README:

[![provesec: A](https://img.shields.io/badge/provesec-A%20%C2%B7%20abc1234-brightgreen)](https://github.com/defi0x1/provesec)

```markdown
[![provesec: A](https://img.shields.io/badge/provesec-A%20%C2%B7%20abc1234-brightgreen)](https://github.com/defi0x1/provesec)
```

The badge is for one commit (`abc1234` here). Run the check again after you change your code. Share the first three lines of your card if you like, but never post details of issues you have not fixed yet.

## More things you can ask

You do not need to learn options. Type the command, then say what you want in plain words:

| You want to… | Type |
|---|---|
| Check your app before launch | `/provesec:provesec launch check` |
| Review your latest changes before you push | `/provesec:provesec` |
| Review a pull request | `/provesec:provesec 123` or paste the PR link |
| Review several pull requests together | `/provesec:provesec 123 and 125` |
| Compare against another branch | `/provesec:provesec against develop` |
| Look only at changes you have not committed | `/provesec:provesec just my uncommitted changes` |
| Get the most careful review | `/provesec:provesec be thorough` |
| Audit the whole project or one folder | `/provesec:provesec audit the whole repo`, `/provesec:provesec src/billing` |
| Check only security, or only code quality | `/provesec:provesec security only`, `/provesec:provesec code only` |
| Check against a business rule | `/provesec:provesec 123. Spec: invoices are visible only to their creator` |

Installed as a personal skill instead of a plugin? Then the command is just `/provesec`. See [Install](#install).

Every review ends with a clear verdict:

| Verdict | Means |
|---|---|
| **Changes required before merge** | This change adds a serious problem |
| **Approve with comments** | Only small problems, questions, or things to confirm |
| **Approve** | Nothing found |

## Why provesec

| Compared with | You usually get | With provesec |
|---|---|---|
| Pattern scanners (Semgrep, Snyk, SonarQube) | Many false alarms. They don't understand who should be allowed to do what | It follows your data step by step and double-checks every finding before reporting it |
| General AI code review | Security is one topic among many, and guesses sound confident | Strict proof rules, an independent second check, and a clear "needs validation" label when something can't be proven |
| A pentest | Expensive, and it comes after you've shipped | Runs on every change, before you merge |

provesec does not replace a pentest. It is the reviewer you can afford on every pull request.

**What it costs:** provesec itself is free and open source. Each run uses your Claude Code plan or API credits, like any other task. In our test, a launch check on a small app cost about $1.30.

**What it never does:** it never changes your code, never posts comments without asking you first, never adds files to your project, and never touches your live app or database.

## What it covers

**Security:** injection, access control, login and sessions, SSRF, XSS, unsafe deserialization, cryptography, denial of service, race conditions, leaked secrets, supply chain, CI/CD, mobile apps, and AI/LLM features.

**Code quality:** correctness and edge cases, business logic, database migrations and API compatibility, error handling, performance, over-engineering (with a simpler alternative), tests, and your repo's own rules from `REVIEW.md` or `CLAUDE.md`. Unclear business rules become questions for the author, not bug reports.

<details>
<summary><b>Full list for security engineers</b></summary>

Ten domain playbooks, chosen automatically from the trust boundaries the change touches:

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

Also:
- **Stacks** ([Supabase](skills/provesec/references/stacks/supabase.md), [Firebase](skills/provesec/references/stacks/firebase.md), [Next.js](skills/provesec/references/stacks/nextjs.md)): RLS and policies, security rules, `NEXT_PUBLIC_` leaks, server actions, middleware-only auth.
- **Mobile** ([Android](skills/provesec/references/mobile/android.md), [iOS](skills/provesec/references/mobile/ios.md), [React Native and Flutter](skills/provesec/references/mobile/cross-platform.md)): OWASP MASVS, ready-to-run greps, and a [table of common misconceptions](skills/provesec/references/mobile/lessons.md).
- **Route inventory** ([attack-surface](skills/provesec/references/attack-surface.md)): every endpoint with the auth control that actually applies to it, for more than 30 frameworks (Express, NestJS, Next.js, FastAPI, Django, Spring, Rails, Laravel, ASP.NET Core, Go, MCP servers and more), plus the patterns that make a "protected" route public.
- **Supply chain and DevSecOps**: lockfiles, registry sources, CVE triage by exploitability and reachability, SBOM, CI token hygiene, disabled or downgraded scanners.
- **Code track severity**: `BLOCKER / MAJOR / MINOR / NIT`, at most 5 nits. Every instance of a confirmed pattern is grouped under one finding so the author can fix them all at once.

</details>

## How it works

1. **Finds the scope.** Your latest changes, a pull request, or the whole project.
2. **Picks the right depth.** Small changes get a standard review. Big or risky ones (more than 400 changed lines or 15 files, new login or payment code, the whole repo) get the deep review.
3. **Hunts.** It follows each input from where it enters to where it is used and asks: who should be allowed to do this, and what actually stops everyone else?
4. **Tries to prove itself wrong.** A separate, fresh reviewer tries to disprove each serious finding. Only findings that survive are reported. The rest are dropped, or listed as "needs validation" with what is missing.
5. **Reports.** Every finding comes with the file and line, the attack path, the smallest fix, and a test to prove it stays fixed.

If the same session wrote the code, provesec hands the review to a fresh reviewer, so nobody grades their own work.

<details>
<summary><b>Deep review in detail</b></summary>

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

The deep review also runs when a change spans several services or three or more security domains, or when you ask for it.

1. **Recon** maps what the change can affect, including similar code *outside* the change.
2. A **coverage table** gives every unit a stable ID, a status and evidence. "I reviewed auth" does not count as coverage.
3. **Parallel hunters** run per domain, each with that domain's rules.
4. A **coverage critic** (and a closing critic) points out what was missed. It proposes coverage, never findings.
5. Every candidate goes to a **fresh verifier** whose job is to disprove it. HIGH and CRITICAL findings get a second verifier. Unverified candidates are never reported as findings.
6. Results are saved per round. When you re-review the same pull request after fixes, it recognizes what was fixed and checks only what changed. From round 3 on, if new problems keep appearing, it says the approach itself may need rework.

The full report structure is in the [report template](skills/provesec/references/report-template.md), and the rules are in [`SKILL.md`](skills/provesec/SKILL.md).

</details>

## Install

You need [Claude Code](https://code.claude.com/docs).

**As a plugin (recommended).** In Claude Code:

```text
/plugin marketplace add defi0x1/provesec
/plugin install provesec@provesec
```

The command is `/provesec:provesec`. Asking "review my changes" or "is my app safe to launch?" works too.
- Update: `/plugin marketplace update provesec`
- Remove: `/plugin uninstall provesec@provesec`

**As a personal skill** (shorter command: `/provesec`). In your terminal:

```bash
git clone https://github.com/defi0x1/provesec.git ~/.claude/provesec
mkdir -p ~/.claude/skills
ln -sfn ~/.claude/provesec/skills/provesec ~/.claude/skills/provesec
```

- Update: `git -C ~/.claude/provesec pull`
- Remove: `rm ~/.claude/skills/provesec`
- For one project only: copy `skills/provesec` into that project's `.claude/skills/provesec`.

**Upgrading from `appsec`** (before 0.7.0): run `rm ~/.claude/skills/appsec`, then install as above. To keep your saved review history, rename `~/.claude/appsec-reviews/` to `~/.claude/provesec-reviews/`.

### Optional tools

provesec works without these. If they are installed, it uses them, and it tells you which ones were missing.

| Tool | Used for |
|---|---|
| [`gitleaks`](https://github.com/gitleaks/gitleaks) | Finding leaked secrets |
| [`trivy`](https://github.com/aquasecurity/trivy) | Known holes in packages, infrastructure files and images |
| [`semgrep`](https://github.com/semgrep/semgrep) | Extra code-pattern rules |
| `gh` / `glab` | Fetching GitHub PRs / GitLab MRs (plain `git fetch` also works) |
| [OWASP Noir](https://github.com/owasp-noir/noir) | Hints for the route inventory |
| [Trail of Bits plugins](skills/provesec/references/tob.md) | Second opinions |

## FAQ

**Will it change my code?** No. At the end it may suggest a next step, like applying a fix or posting PR comments, and does it only if you say yes.

**Do I need GitHub or GitLab?** No. It works on any local git repo. A remote is only needed to fetch pull requests by number.

**Will it flag everything?** No, on purpose. If it can't prove something, it says so instead of guessing.

**What language does it answer in?** Yours. Code stays in English.

**Does the report include my personal details?** No. Reports cover the code only: no usernames, hostnames or local paths. The launch card shows the commit date, not when you ran it.

<details>
<summary><b>Repository layout</b></summary>

```text
.claude-plugin/
├── plugin.json                      plugin manifest
└── marketplace.json                 single-plugin marketplace (this repo)
assets/
└── social-preview.png               image for link previews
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

</details>

## Contributing

Issues and pull requests are welcome, especially missed bugs, false alarms, and new playbooks. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Acknowledgements

The hunting method, domain playbooks, deep-review engine and the agent/MCP section were adapted from [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT), rewritten and condensed for Claude Code. The per-framework route and auth knowledge was distilled from [OWASP Noir](https://github.com/owasp-noir/noir) (MIT). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Disclaimer

provesec helps reviewers. It does not replace a security audit or penetration test. Findings come from an AI model and should be checked by a person.

## License

[MIT](LICENSE)
