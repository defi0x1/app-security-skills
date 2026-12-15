# Stack: Next.js

Use when the repo has `next` in `package.json`. Route-level auth (route handlers, `pages/api`, middleware matchers, server actions as endpoints) is in [attack-surface.md](../attack-surface.md); this file covers what Next.js leaks or trusts beyond routes.

## Discipline

- Code in a `'use client'` file, and every prop passed from a Server Component to a Client Component, ends up in the browser. Data crossing that line is public to the user who loads the page.
- Server actions are public POST endpoints: anyone can call them with any arguments, regardless of which page shows the button.
- Middleware is a convenience layer. Auth must also be enforced where data is read or changed.
- Hosting behavior (Vercel firewall, headers set by the platform) not in the repo: **Needs validation**.

## What to hunt

| Check | It is a finding when | Not a finding |
|---|---|---|
| Secrets in public env | A secret in a `NEXT_PUBLIC_*` variable (inlined into the client bundle): service keys, API secrets, signing keys | Public identifiers (analytics IDs, publishable keys) |
| Server data leaking to the client | A Server Component passes a whole DB record or user object to a Client Component (password hash, tokens, other users' emails, internal flags) | Passing only the fields the UI shows |
| Server action without authz | A `'use server'` function changes data without checking the session **and** ownership of the target id inside the action | Actions that call an auth helper and scope the query by user |
| Server action input trust | The action trusts arguments for `userId`, `role`, `price`, `tenantId` | Values taken from the session on the server |
| Middleware-only auth | Pages or route handlers rely only on `middleware.ts`; versions before 12.3.5 / 13.5.9 / 14.2.25 / 15.2.3 allow a full middleware bypass with the `x-middleware-subrequest` header (CVE-2025-29927) | Patched version and auth re-checked in the data layer |
| Secrets imported into client code | A module that reads secrets or the DB is importable from client components (no `import 'server-only'`) and is actually imported by one | Server-only modules |
| Image optimizer as a proxy | `images.remotePatterns` with `hostname: '**'` or broad `domains`: anyone can make the server fetch and resize arbitrary URLs (cost, and SSRF if internal hosts resolve) | Specific trusted hosts |
| Revalidate / draft endpoints | `revalidatePath`/`revalidateTag` or draft-mode routes callable without a secret, or with a secret hardcoded or `NEXT_PUBLIC_*` | Secret from server env compared in constant time |
| Trusting forwarded headers | `headers().get('x-forwarded-for')` / `x-forwarded-host` used for authz, rate limits or building reset links when the app is not behind a proxy that overwrites them | Platform-set headers behind a known proxy (Needs validation if not visible) |

Severity: secret key in `NEXT_PUBLIC_*` or unauthenticated data-changing server action: HIGH to CRITICAL depending on what the key or action reaches. Server data leak: MEDIUM to HIGH depending on the data. CWE-200 / CWE-862 / CWE-798.

## Commands

```bash
grep -rnoE 'NEXT_PUBLIC_[A-Z0-9_]*(SECRET|SERVICE|PRIVATE|TOKEN|PASSWORD|KEY)[A-Z0-9_]*' --include=*.{js,jsx,ts,tsx} --include='.env*' . 2>/dev/null | grep -v node_modules
grep -rlE "^['\"]use server['\"]" --include=*.{js,ts,tsx} . 2>/dev/null | grep -v node_modules     # read each action for session + ownership checks
grep -rnE "remotePatterns|hostname: *['\"]\*\*['\"]|domains: *\[" next.config.* 2>/dev/null
grep -rnE 'revalidate(Path|Tag)|draftMode\(\)' --include=*.{js,ts,tsx} app pages 2>/dev/null
grep -E '"next" *:' package.json 2>/dev/null                                                                   # version for CVE-2025-29927
```

## Verification before reporting

1. For a leak, show the Server Component, the prop, and the sensitive field that reaches the client.
2. For a server action, show that it is exported from a `'use server'` file and that no session or ownership check runs before the write.
3. For a version-dependent issue, quote the resolved version from the lockfile, not only the range in `package.json`.
