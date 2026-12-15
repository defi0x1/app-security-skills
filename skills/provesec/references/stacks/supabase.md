# Stack: Supabase

Use when the repo has `supabase/` (migrations, `config.toml`), `@supabase/supabase-js`, `supabase-py`, or `createClient(...supabase...)`. Supabase exposes the Postgres `public` schema directly to browsers through its REST/GraphQL API: **row-level security (RLS) is the authorization layer**, not your backend code. This is the most common data leak in AI-built apps.

## Discipline

- The `anon` (publishable) key is public by design. Finding it in client code is **not** a finding. The question is what that key can read or write.
- The `service_role` (secret) key bypasses RLS. In any client bundle, mobile app or public env var it is a finding.
- RLS enabled with **no** policy denies everything through the API: safe, not a finding.
- If the schema and policies are not in the repo (no migrations, schema managed only in the dashboard): **Needs validation**. The owner can check with the dashboard Security Advisor or `supabase db lint`; do not query a live project.
- Only schemas exposed through the API matter (by default `public`, plus anything in `[api] schemas` in `config.toml`).

## What to hunt

| Check | It is a finding when | Not a finding |
|---|---|---|
| Table without RLS | A table in an exposed schema is created and never gets `enable row level security` | Tables in unexposed schemas; RLS enabled later in another migration |
| Permissive policy | `using (true)` / `with check (true)` on data that belongs to a user or tenant; `to anon` on private data; `auth.role() = 'authenticated'` as the only condition on per-user data (every signed-up user reads everyone's rows) | Truly public data (catalog, published posts) with read-only `using (true)` |
| Insert without ownership check | `for insert with check (true)` or no `user_id = auth.uid()` in `with check`: a user creates rows owned by someone else | — |
| Authz from user-editable metadata | A policy or function trusts `auth.jwt() -> 'user_metadata'` (or `raw_user_meta_data`) for role or tenant. Users can change it themselves with `auth.updateUser` | `app_metadata` (only the service role can set it) |
| View bypassing RLS | `create view` over RLS-protected tables in an exposed schema without `with (security_invoker = true)`: the view runs as its owner and ignores the caller's RLS | Views in unexposed schemas; `security_invoker` views |
| `security definer` function | Callable through `rpc()` by `anon`/`authenticated` (execute not revoked), runs as owner, bypasses RLS, and does not check `auth.uid()` itself; or no fixed `search_path` | Definer functions that check the caller and set `search_path = ''` |
| `service_role` key exposure | Used in browser/mobile code, or in `NEXT_PUBLIC_*`, `VITE_*`, `EXPO_PUBLIC_*`, `PUBLIC_*`, `REACT_APP_*` variables | Server-only code reading a non-public env var |
| Storage | A bucket created `public` holding private files; `storage.objects` policies that do not scope by owner or folder (`auth.uid()::text = (storage.foldername(name))[1]`) | Public buckets for public assets |
| Edge functions | `verify_jwt = false` in `supabase/config.toml` for a function doing privileged work without its own auth check | Webhooks that verify a signature instead |

Severity: service role key exposed, or a table of user data with no RLS: CRITICAL (whole data store readable by anyone with the public key). Permissive policy or metadata-based escalation: HIGH. CWE-862 / CWE-284 / CWE-798.

## Commands

```bash
# Tables created in public vs tables with RLS enabled (migrations only; run with bash)
T=$(mktemp -d)
norm() {  # -> bare table names in the public schema
  tr 'A-Z' 'a-z' | sed -E 's/^(create|alter) table +(only +)?(if (not )?exists +)?//; s/ +enable row level security$//; s/"//g' \
    | awk -F. 'NF==1 {print $1} NF==2 && $1=="public" {print $2}' | sort -u
}
grep -rhoiE 'create table +(if not exists +)?("?[a-z0-9_]+"?\.)?"?[a-z0-9_]+"?' supabase/migrations 2>/dev/null | norm > "$T/created"
grep -rhoiE 'alter table +(only +)?(if exists +)?("?[a-z0-9_]+"?\.)?"?[a-z0-9_]+"? +enable row level security' supabase/migrations 2>/dev/null | norm > "$T/rls"
comm -23 "$T/created" "$T/rls"      # tables with no RLS: each one is a lead
# Risky patterns
grep -rnEi 'using \(true\)|with check \(true\)|user_metadata|security definer|create (or replace )?view|public *(=|:) *true' supabase/ 2>/dev/null
grep -rnE 'verify_jwt *= *false' supabase/config.toml 2>/dev/null
grep -rnE '(NEXT_PUBLIC|VITE|EXPO_PUBLIC|PUBLIC|REACT_APP)_[A-Z_]*SERVICE_ROLE|service_role' --include=*.{js,jsx,ts,tsx,vue,svelte,dart,swift,kt} --include='.env*' . 2>/dev/null | grep -v node_modules
```

## Verification before reporting

1. Quote the migration line that creates the table or policy and show that no later migration fixes it.
2. Name the caller (`anon` with the public key, any signed-up user) and the rows they can read or write.
3. Confirm the table holds data that is not meant to be public (user profiles, messages, orders, files).
