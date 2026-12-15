# Attack surface: route inventory and unprotected routes

Use in Phase 0 inventory (new route, handler, consumer, tool) and in deep-review recon. Goal: list every entry point with the auth/authz control that actually applies to it, then hunt the rows with no control. Broken access control is the most common real finding; this file finds the leads, and [secure-coding-patterns.md](secure-coding-patterns.md) section 2 says what is wrong with them. Distilled from OWASP Noir (MIT, Copyright 2022 HAHWUL): its framework analyzers (how routes are declared) and framework auth taggers (what makes a route protected).

## 1. Method

1. **Enumerate entry points**: HTTP routes, RPC procedures, GraphQL operations, server actions, WebSocket/channel handlers, message consumers, MCP tools. Use the patterns in section 3, then read the router files and mounts they point to. File-based routers (Next.js, SvelteKit, Nuxt, Remix) are enumerated by path, not by grep alone.
2. **Resolve the full URL**: mount prefix + group/scope/controller prefix + route path + global prefix/basePath. A prefix you cannot resolve stays `unresolved`; never treat it as global.
3. **Attach the effective control** to each row, from every layer that covers it: global (app middleware, fallback policy, default permission class, global guard), group/prefix/scope/module, class/controller, method/route, handler body. Record the source as `file:line`.
4. **Apply overrides**: the nearest explicit marker wins (method over class, route over group); an explicit public marker removes inherited protection; a skip/except list removes it for named actions only.
5. **List the hits**: rows with no control, rows with an explicit public marker, rows whose control is optional or method-split, rows marked `unresolved`.
6. **Verify each hit** through the 5 gates in [review.md](../workflows/review.md). A hit is a lead, not a finding.

Inventory row: `METHOD /full/path | handler file:line | control (authn / authz / none / public marker / unresolved) | control source file:line | notes`.

It is **not** a finding when:
- The route is public by design and the spec agrees: login, signup, reset request, health, public catalog, static assets, OAuth callback, a webhook that verifies a signature or secret.
- The action is not sensitive: no data of another principal, no state change, no cost or resource amplification.
- Another layer blocks it: a check in the handler or service, a DB row-level policy, a tenant filter in every query, a gateway rule in the repo that covers this exact path and method. Then the missing route-level control is hardening.
- A route is authenticated but lacks authz: a finding only when the action goes beyond what that principal may already do (IDOR, role or tenant escape), not by itself.
- The decisive control lives outside the repo (gateway, ingress, service mesh, IdP policy): **Needs validation**, with the missing fact (rule for this path and method) and a safe way to check it.

## 2. Per-framework markers

Route patterns are in section 3, under the key given in the first column.

| Framework (pattern key) | Auth/authz markers (route is protected) | Explicit public markers | Bypass shapes to check |
|---|---|---|---|
| Express (`express`) | Middleware in the route args, or `app/router.use(prefix, mw)` above the route on a covering prefix: `passport.authenticate('jwt'/'bearer'/'basic')`, `expressjwt()`, express-basic-auth, `ensureLoggedIn`, `requiresAuth()`, express-oauth2-jwt-bearer `auth()`/`requiredScopes`. Custom middleware counts only if its body refuses (401/403, `next(err)`, redirect to login) | `expressjwt({credentialsRequired:false})`, `.unless({path})`, passport `anonymous` | `use()` registered after the route; middleware that verifies a token then always calls `next()`; `if (!req.headers.authorization) return next()`; 401 only under `if (req.method !== 'GET')`; passport `session` strategy passes with no user; `local`/OAuth strategies are login entry points, not guards; `(err, req, res, next)` is an error handler, not a guard |
| Fastify (`fastify`) | `onRequest`/`preHandler` hook (`addHook` or route option) that replies 401 or calls `request.jwtVerify()`; `fastify.auth([...])`; `@fastify/autoload` autohooks | A route `config` key that a gate hook tests (`config: { public: true }`) | Hook inside a plugin registered without `fastify-plugin` (`fp`) is encapsulated and does not reach siblings or parent; `fastify.auth([a,b])` is OR unless `relation:'and'`; `if (!token) return done()` first = optional; `!req.session` is always false with `@fastify/session`; autohooks reach subfolders only with `cascadeHooks` |
| Hono (`hono`) | `jwt()`, `bearerAuth()`, `basicAuth()` from `hono/*` in route args or `app.use('/x/*', mw)`; custom middleware judged by its body | None | `use('/admin', mw)` matches only `/admin`, not `/admin/x` (needs `/admin/*`); `use()` on another app instance, below the route, or with an interpolated path; sub-app mounted with `app.route()` has only its own `use()` |
| NestJS, tsoa, routing-controllers, Ts.ED (`nestjs`) | `@UseGuards(*AuthGuard*)` on method or class; global `{ provide: APP_GUARD }` / `useGlobalGuards(new XGuard())`; authz `@Roles`/`@Permissions`/`@CheckPolicies` + a guard that reads them; `consumer.apply(mw).forRoutes()`; tsoa `@Security`, `@Authorized`, `@Authenticate` | `@Public()`, `@SkipAuth()`, `@AllowAnonymous()`, tsoa `@NoSecurity()`, `SetMetadata('isPublic', true)`; `forRoutes` `exclude()` | `@Roles` with no guard reading that key enforces nothing; guard reads handler metadata only (`reflector.get(key, handler)`) so class-level markers are ignored, or `getAllAndOverride` lets a method marker replace the class one; Passport guard `handleRequest` returning `null` user = optional; `@ApiBearerAuth`/`@ApiSecurity` are Swagger docs only; global guard registered only in a test bootstrap |
| Next.js (`nextjs`) | No route-level syntax. In-body check that answers 401/403 on a missing session or wrong server secret; wrapper `export const GET = withAuth(handler)` / `export default withAuth(handler)`; helper that throws unauthorized | None | `middleware.ts` `config.matcher` that misses or excludes the path (Noir does not read the matcher: check it by hand); every exported function of a `'use server'` file is a directly callable POST endpoint, a page/layout check does not protect it; pages/api handler that checks only for some `req.method` branches; secret compared with a `NEXT_PUBLIC_*` value (shipped to the browser); middleware-only auth on versions affected by the `x-middleware-subrequest` bypass (CVE-2025-29927): version decides, check it |
| SvelteKit, Nuxt, Remix (`sveltekit`, `nuxt`, `remix`) | SvelteKit `hooks.server.ts` `handle` path check, check in `load`/`actions`/`+server` handler; Nuxt `server/middleware/*`, `requireUserSession(event)` (nuxt-auth-utils); Remix `requireUser(request)` in each `loader`/`action` | None | Form `actions` are separate POST endpoints: a guarded `load` does not guard them; hook path test `startsWith('/admin')` misses `/api/admin`; Nuxt app `middleware/` (client route middleware) does not protect `server/api`; Remix parent layout loader does not protect child `action` or resource routes. Noir has no auth tagger here: all manual |
| tRPC (`trpc`) | Procedure built from a builder that stacks `.use(mw)` where `mw` throws `TRPCError({ code: 'UNAUTHORIZED' \| 'FORBIDDEN' })` | `publicProcedure`, or any builder without such middleware | Builder named `protectedProcedure` whose middleware only fills `ctx` and never throws; authenticated procedure with no owner/tenant check on the input id; router also mounted under a REST or Next.js adapter path |
| GraphQL: Apollo, Yoga, NestJS GraphQL, Strawberry, Graphene (`apollo`) | Per-resolver or per-field: graphql-shield rule, `@auth` directive, type-graphql `@Authorized`, `@UseGuards(GqlAuthGuard)`, Strawberry `permission_classes`, context user check in the resolver | shield `allow`, `fallbackRule: allow` | Auth only on the HTTP endpoint while resolvers do no object-level authz; nested field resolvers (`User.email`) reachable from any query that returns the type; mutations unguarded while queries are guarded. Noir only marks the endpoint as GraphQL |
| Django + DRF (`django`) | `@login_required`, `@permission_required`, `@user_passes_test`, `@staff_member_required`, `@method_decorator(x, name="dispatch")`, `LoginRequiredMixin`/`PermissionRequiredMixin`/`UserPassesTestMixin`; Django 5.1 `LoginRequiredMiddleware`; DRF `permission_classes` (`IsAuthenticated`, `IsAdminUser`, `DjangoModelPermissions`, `HasAPIKey`), `DEFAULT_PERMISSION_CLASSES` | `@login_not_required`, `permission_classes = [AllowAny]` or `[]`, `LoginView`/`PasswordReset*View` | DRF default is `AllowAny` when settings omit `DEFAULT_PERMISSION_CLASSES`; `IsAuthenticatedOrReadOnly`/`...AnonReadOnly` leave GET/HEAD/OPTIONS open; `get_permissions()` varies by action; `method_decorator` on one method covers that verb only; `if request.method == "POST":` check leaves GET; custom middleware exempting `request.path.startswith(...)`; `csrf_exempt` is not auth |
| FastAPI (`fastapi`) | `Depends(...)`/`Security(...)` of an auth callable in the endpoint, `APIRouter(dependencies=[...])`, `include_router(..., dependencies=[...])`, `FastAPI(dependencies=[...])`; `@app.middleware("http")` that refuses | None | `OAuth2PasswordBearer(auto_error=False)`/`HTTPBearer(auto_error=False)` returns `None`: the dependency must raise itself; dependency named like auth that only loads data; same router included twice, once without dependencies; `app.mount()` sub-app does not get the app's route dependencies; class middleware via `add_middleware` must be read |
| Flask (`flask`) | `@login_required`, `@jwt_required()`, `@roles_required`/`@roles_accepted`, `@auth_required`, flask-httpauth `@auth.login_required`, AppBuilder `@protect`/`@has_access`, APIFairy `@authenticate`; `bp.before_request` hook that refuses; flask-restx `Resource.method_decorators` | `jwt_required(optional=True)`, `@jwt_optional`, `LOGIN_DISABLED`, AppBuilder `AUTH_ROLE_PUBLIC` | Auth decorator placed above `@app.route` (the route registers the unwrapped function); `before_request` that returns early for some paths or methods; `if request.method == "GET": return page()` before the check |
| Spring MVC + Spring Security (`spring`) | `SecurityFilterChain` `authorizeHttpRequests`: `requestMatchers(..).authenticated()/hasRole()/hasAuthority()`, `anyRequest().authenticated()`; method security `@PreAuthorize`/`@Secured`/`@RolesAllowed`; `HandlerInterceptor` with `addPathPatterns` that 401s; servlet `Filter` that 401s; Shiro filter chain | `permitAll()`, `anonymous()`, `@PermitAll`, `web.ignoring()`, `excludePathPatterns`, filter `shouldNotFilter`, Shiro `anon` | First matching rule wins: a broad `permitAll` above a specific rule; `securityMatcher` scopes a chain, other paths fall to another chain by `@Order`; method annotations do nothing without `@EnableMethodSecurity` (or `prePostEnabled=true` on Spring Security 5); `SecurityAutoConfiguration` excluded = no default chain; rules on one `HttpMethod` leave other verbs; Spring Data REST exposes repositories as routes with no controller |
| JAX-RS, Quarkus, Micronaut (`jaxrs`) | `@RolesAllowed`, Quarkus `@Authenticated`/`@PermissionsAllowed`, Micronaut `@Secured(...)`; `ContainerRequestFilter` that `abortWith(401)` (global when `@Provider` or registered; only annotated endpoints when it has a `@NameBinding`); Quarkus `quarkus.http.auth.permission.*`, `deny-unannotated-endpoints` | `@PermitAll`, `@Secured(SecurityRule.IS_ANONYMOUS)`, Quarkus `policy=permit` | Method annotation replaces the class one (`@PermitAll` on a method of a `@RolesAllowed` class); filter that skips OPTIONS or skips annotated endpoints; `%dev.`/`%prod.` config keys differ per profile; Micronaut JSR-250 annotations need the mapper processor in the build; an app `SecurityRule` can decide first |
| Rails (`rails`) | `before_action :authenticate_user!` (Devise), `:require_login`, `:authenticate_*`, `:doorkeeper_authorize!`, Rails 8 `require_authentication`; authz Pundit `authorize`, CanCanCan `authorize!`/`load_and_authorize_resource` | `skip_before_action :authenticate_user!` (with `only:`/`except:`/`if:`), Rails 8 `allow_unauthenticated_access` | Callback in `ApplicationController` skipped in a subclass; `only:`/`except:` list not updated for a new action; `if:`/`unless:` reading request data; skipping authn does not remove a Pundit/CanCanCan check, but a policy may permit a `nil` user; mounted engines (admin, job dashboards) sit outside the controller chain |
| Laravel (`laravel`) | Middleware `auth`, `auth:sanctum`, `auth:api`, `auth.basic`, `verified`, `can:ability` on route or `Route::middleware(..)->group()`; controller `$this->middleware('auth')`; `$this->authorize()`, `Gate::authorize()`, FormRequest `authorize()` | `guest` middleware, `->withoutMiddleware('auth')`, controller middleware `->except([...])` | Route declared outside the group closure; `Gate::allows()` result not acted on; `except` list missing a new action; `signed` and `throttle` are not auth; `routes/api.php` and `web.php` get different default middleware groups |
| ASP.NET Core (`aspnet`) | `[Authorize]` (roles/policy) on class or action, `.RequireAuthorization()` on endpoint or `MapGroup`, `FallbackPolicy = ...RequireAuthenticatedUser()`, global `AuthorizeFilter`, `MapControllers().RequireAuthorization()`; MVC 5 `filters.Add(new AuthorizeAttribute())` | `[AllowAnonymous]`, `.AllowAnonymous()` | `[AllowAnonymous]` beats every `[Authorize]`, inherited or global; no fallback policy = unannotated endpoints are public; an endpoint-mapping extension that maps on `app` instead of the protected group (`app.MapOrdersApi()` vs `group.MapOrdersApi()`) does not get the group's `.RequireAuthorization()`; custom filter that sets `context.Result = new ForbidResult()` only on some branches |
| Go net/http (`gonet`) | Wrapper at registration `mux.Handle("/x", auth(h))`, whole-mux wrap `auth(mux)`, `h = withAuth(h)` | None | Wrapper on some registrations only; subtree `/admin/` vs exact `/admin`; wrapper order (outermost runs first); middleware that passes when the header is absent |
| gin, echo (`ginecho`) | `Use(authMW)` on engine or group, middleware arg `r.GET("/x", auth, h)`; echo `echojwt`/`middleware.JWTWithConfig` | echo middleware config `Skipper:`; `...Optional...` builders | gin: `Use` covers only routes registered after it (echo `e.Use` covers all); sibling groups `api := r.Group("/api")`, `admin := r.Group("/admin")` are separate scopes, not nested; group prefix built from a variable is unknown; `if token == "" { c.Next(); return }` = optional; middleware that logs but never `Abort()`s |
| chi, fiber (`chifiber`) | chi `r.Use(auth)` inside `Route`/`Group` closure covers the closure, `r.With(auth).Get(...)`; fiber `app.Group("/x", auth)`, `app.Use("/x", auth)` | None | Route registered outside the closure; `Mount` of a sub-router built elsewhere without its own `Use`; fiber handlers registered before `Use` |
| Ktor (`ktor`) | `authenticate("name") { ... }` block enclosing the routes; `call.principal<T>()` with a null refusal | Routes outside every `authenticate` block; `authenticate(optional = true)`; `strategy = AuthenticationStrategy.Optional` | Route in a sibling `route {}` block outside `authenticate`; principal read without refusing `null` |
| Phoenix, Plug (`phoenix`) | `pipe_through` a pipeline whose plug halts (`Guardian.Plug.EnsureAuthenticated`, `Plug.BasicAuth`, phx.gen.auth `:require_authenticated_user`); `live_session ..., on_mount: {..., :ensure_authenticated}`; controller `plug :require_user when action in [...]` | Scope without an auth pipeline; `:redirect_if_user_is_authenticated` is guest-only | Plug that loads the user (`VerifyHeader`, `fetch_current_user`) but never halts; phx.gen.auth puts public and authed routes in separate `scope "/"` blocks, so the prefix tells nothing; `when action in [...]` missing a new action; `live` routes guarded by the pipeline but not by `on_mount` (pipeline does not run on socket reconnect); `forward` to a Plug outside the pipeline |
| MCP servers (`mcp`) | HTTP transport (Streamable HTTP/SSE) behind auth middleware or OAuth; per-tool authz in the handler | stdio transport (trust = the parent process) | HTTP transport mounted on an app route without auth middleware; tool doing privileged work with the server's own credentials for any caller; Noir lists tools/resources/prompts (`--protocol mcp`) but does not judge their auth. Tool abuse: [ai-llm-security.md](ai-llm-security.md) |
| WordPress (`wordpress`) | `register_rest_route(..., ['permission_callback' => fn])`: `current_user_can()` is authz, `is_user_logged_in()` authn | `'permission_callback' => '__return_true'`; `wp_ajax_nopriv_*` hooks | Missing `permission_callback` (public, with a notice); `current_user_can('read')` holds for every subscriber; nonce check alone is CSRF, not authz |

## 3. Route declaration patterns (validated)

Each line is `key: command`; run the command with bash (it relies on brace expansion in `--include`) from the repo root (MR: inside `$SNAP`) and add `--exclude-dir={node_modules,vendor,dist,build,.git}`. Each pattern below hit Noir's own fixtures for that framework (`spec/functional_test/fixtures/<lang>/<framework>*`). Treat hits as a starting list, then read router files, mounts and includes.

```bash
express:   grep -rEn --include=*.{js,ts,mjs} '\b\w*([aA]pp|[rR]outer|api)\.(get|post|put|patch|delete|all|use|route)\('
fastify:   grep -rEn --include=*.{js,ts} '\b\w*([fF]astify|app|server|instance)\.(get|post|put|patch|delete|route|register|addHook)\('
hono:      grep -rEn --include=*.{js,ts,tsx} '\b\w*([aA]pp|api|[rR]oute[rs]?)\.(get|post|put|patch|delete|all|on|use|route|basePath)\('
nestjs:    grep -rEn --include=*.ts '@(Controller|Get|Post|Put|Patch|Delete|All|UseGuards|Public)\('
nextjs:    grep -rEn --include=*.{js,ts,tsx} 'export (async )?(function|const) (GET|POST|PUT|PATCH|DELETE|HEAD|OPTIONS)\b|^.use server.;?$'
           # plus: find . -path '*/pages/api/*' -o -name 'route.[jt]s' -o -name 'middleware.[jt]s'
sveltekit: grep -rEn --include=*.{js,ts} 'export (const|async function|function) (GET|POST|PUT|PATCH|DELETE|load|actions)\b'
nuxt:      grep -rEn --include=*.{js,ts} 'define(Cached)?EventHandler\('
remix:     grep -rEn --include=*.{js,ts,tsx} 'export (async )?(function|const) (loader|action)\b'
trpc:      grep -rEn --include=*.ts '\w*[pP]rocedure\b.*\.(query|mutation|subscription)\('
apollo:    grep -rEn --include=*.{js,ts,graphql} '\b(Query|Mutation|Subscription)\s*:\s*\{|type (Query|Mutation|Subscription)\b'
django:    grep -rEn --include=*.py '\b(path|re_path|url)\(|router\.register\(|permission_classes'
fastapi:   grep -rEn --include=*.py '@\w+\.(get|post|put|patch|delete|api_route|websocket)\(|include_router\(|APIRouter\('
flask:     grep -rEn --include=*.py '@\w+\.(route|get|post|put|patch|delete|before_request)\b|add_url_rule\(|register_blueprint\('
spring:    grep -rEn --include=*.{java,kt} '@(Request|Get|Post|Put|Patch|Delete)Mapping\b|\b(requestMatchers|antMatchers|mvcMatchers|securityMatcher|anyRequest)\('
jaxrs:     grep -rEn --include=*.{java,kt} '@(Path|GET|POST|PUT|DELETE|PATCH|Controller|Get|Post|Put|Delete)\b'
rails:     grep -rEn --include=*.rb '^\s*(get|post|put|patch|delete|match|resources?|namespace|scope|mount|draw)\b' config/
laravel:   grep -rEn --include=*.php 'Route::(get|post|put|patch|delete|any|match|resource|apiResource|middleware|group|prefix|controller)\('
aspnet:    grep -rEn --include=*.cs '\[(Http(Get|Post|Put|Delete|Patch)|Route|Authorize|AllowAnonymous)\b|\.Map(Get|Post|Put|Delete|Patch|Group|Methods|Controllers)\('
gonet:     grep -rEn --include=*.go '\.(HandleFunc|Handle)\('
ginecho:   grep -rEn --include=*.go '\.(GET|POST|PUT|PATCH|DELETE|Any|Group|Use)\('
chifiber:  grep -rEn --include=*.go '\.(Get|Post|Put|Patch|Delete|All|Route|Mount|Group|With|Use)\('
ktor:      grep -rEn --include=*.kt '\b(routing|route|authenticate|get|post|put|patch|delete)\s*(\(|\{)'
phoenix:   grep -rEn --include=*.{ex,exs} '^\s*(get|post|put|patch|delete|match|resources|live|forward|scope|pipe_through|pipeline)\b'
mcp:       grep -rEn --include=*.{js,ts,py,go,java,kt,cs} '\.(registerTool|registerResource|registerPrompt|tool|resource|prompt)\(|@\w+\.(tool|resource|prompt|list_tools|call_tool)\b|\b(AddTool|addTool)\(|\[McpServerTool|SyncToolSpecification'
wordpress: grep -rEn --include=*.php 'register_rest_route\(|permission_callback|wp_ajax_nopriv_'
```

The `ktor`, `ginecho` and `chifiber` patterns are noisy (any `get(`/`.Get(` call). Filter to files that import the framework.

## 4. Generic heuristics and failure modes

How to decide a control applies (rules Noir's taggers encode):

| Rule | Detail |
|---|---|
| A guard must be able to refuse | Count a middleware, hook, filter or plug only if its definition turns away an anonymous caller: 401/403, redirect to login, thrown unauthorized error, halt/abort. A name (`authMiddleware`, `verifyToken`) alone is a weak signal; a body that decodes a token and always continues is not a guard |
| Login is not protection | The strategy on `POST /login` or an OAuth callback (passport `local`, OIDC) is the anonymous entry point |
| Optional auth is no auth | `credentialsRequired:false`, `auto_error=False`, `optional=True`, `AuthenticationStrategy.Optional`, `if (!token) return next()`, a guard returning a `null` user: the route is reachable anonymously; the handler must check |
| Method split | A refusal under `if method != GET` (or a DRF `...OrReadOnly` class) protects only some verbs. Inventory per method |
| Metadata is not enforcement | `@Roles`, `@Permissions`, `SetMetadata`, OpenAPI `security`, `@ApiBearerAuth` do nothing unless a guard reads them. Find the reader and check whether it reads handler, class, or both |
| Scope inheritance | Prefixes match by segment (`/api` covers `/api/x`, not `/apix`). Sibling groups do not nest. Closure groups end at their brace; assignment groups (`g := r.Group()`) are not delimited by braces |
| Order matters | Middleware registered after a route does not cover it (Express, gin, fiber). Security rules match first-wins (Spring). A `skip`/`except` applies to the named actions only |
| A setting can open it | Feature flags, `LOGIN_DISABLED`, public roles, profile-specific config (`%dev.`), env toggles. Record the setting; if production value is not in the repo: Needs validation |
| Tests do not count | Guards set in test or e2e bootstrap files do not protect real routes |

Where inference fails, and what to do:

| Failure mode | Action |
|---|---|
| Dynamic registration: loops over route tables, computed paths, non-literal group prefixes, route factories | Read the table or factory. If still unresolved, mark the row `unresolved`; do not assume protected or public |
| Custom decorator, wrapper or base class | Read its definition (one or two hops). Until read, the control is unknown, not present |
| Config-driven or generated routing: Spring Data REST, Rails engines, CMS plugins, OpenAPI codegen, `serverless.yml`, framework admin panels | Enumerate them as routes too; they often have no controller file to grep |
| Auth enforced in a gateway, ingress, service mesh or IdP outside the repo | **Needs validation**: name the path and method, the gateway rule that must exist, and how the owner can confirm it. In-repo gateway config: a catch-all `/` rule, a prefix rule with a rewrite, or a host-only rule does not prove coverage |
| Monorepo or several apps | Middleware of one app covers none of the others; check which app serves the route |
| Tool output (Noir or similar) | Coverage varies widely by framework (Noir's own spec-agreement scoreboard at the time of writing: ASP.NET Core MVC and Ktor recall under 10%, Spring under 60%). No tool output is a complete inventory, and "no guard found" is not "no guard" |

## 5. Optional tool: Noir as a location hint

Use only if `noir` is already installed from an official release. The flags below come from Noir's v1 documentation and were not run while writing this file: confirm them with `noir --help` before use. Never build or install it from the repo under review. Its output is a **lead** that points to files and lines; every row must still be read in source and pass the gates.

- A plain `noir scan` makes no network requests. Do not add `-P` (clones rules with git) unless with `--passive-scan-no-update-check`, and never `--ai-provider`, `--probe`, `--probe-via`, `--status-codes`, `--exclude-codes`, `--export-es`, `--export-opensearch`, `--export-webhook`. Use a fresh `NOIR_HOME` so a user config file cannot turn those on. Run it in the same no-network sandbox as other tools ([SKILL.md](../SKILL.md) rule 9).
- Noir reads files only; it does not execute the scanned code.

```bash
export NOIR_HOME="$(mktemp -d)"; OUT="$(mktemp -d)/noir.json"
noir scan . -T --include path -f json -o "$OUT" --no-color     # -T: all taggers, incl. framework auth taggers
noir query --no-guard --from "$OUT" -f text                    # rows with no auth/authz tag found
noir query --reachable-by anonymous --from "$OUT" -f text      # open, or behind a guard Noir could not read
noir query --guard --resolution heuristic --from "$OUT"        # guards inferred from names only: verify first
noir query --tag admin,debug,api_docs,export,backup --no-guard --from "$OUT"
noir query --diff-ref origin/main --change added --no-guard .  # MR mode: new routes without a guard
noir scan . -f access-matrix --no-color                        # who can reach each endpoint (Markdown)
```

Reading the output: an `auth`/`authz` tag names the tagger and the evidence; `resolution: heuristic` means name or text matching; an `anonymous` tag means an explicit public declaration; no tag means nothing was found. Frameworks without an auth tagger (SvelteKit, Remix, GraphQL resolvers, MCP) always come out untagged.

## 6. Parameter and endpoint hints (hunting only)

Noir tags parameters by name words and endpoints by path segment. A match is a reason to trace the value to a sink, never a finding.

| Class | Parameter name words (split on `_`, `-`, camelCase) | Trace to |
|---|---|---|
| SSRF | `url`, `uri`, `dest`, `redirect`, `callback`, `host`, `port`, `domain`, `site`, `feed`, `next`, `return`, `continue`, `path`, `dir` | Outbound HTTP client, URL fetch, webhook sender, image/PDF renderer |
| Open redirect | Endpoint segment `redirect`, `redir`, `goto`; params `next`, `return`, `continue`, `redirect_uri` | `Location` header, `redirect()`, OAuth redirect URI check |
| SQL/NoSQL injection | `sort`, `order`, `column`, `field`, `filter`, `where`, `search`, `keyword`, `table`, `row`, `select` | Raw query, `ORDER BY` built from input, ORM raw/native query |
| IDOR | `id`, `*_id`, `*Id`, `user`, `account`, `order`, `doc`, `key`, `group`, `profile` (query and path params) | Lookup by id without owner/tenant filter |
| File path / inclusion | `file`, `document`, `folder`, `root`, `path`, `pdf`, `template`, `style` | File open, `send_file`, include/require, archive extract |
| Command injection | `cmd`, `exec`, `execute`, `daemon`, `host`, `ip`, `cli`, `log`, `download`, `upload` | Shell or process spawn |
| SSTI | `template`, `preview` | Template compiled from input |
| Debug / privileged switch | `debug`, `dbg`, `test`, `admin`, `shell`, `toggle`, `enable`, `disable`, `cfg`, `grant` | Branch that bypasses checks or exposes internals |
| Server-side proxy | Endpoint segment `proxy`, `oembed`, `unfurl`; or `fetch`/`preview`/`scrape`/`screenshot` with a `url`/`target`/`src`/`image_url` param | SSRF and credential forwarding |

High-value endpoint purposes to put first in the inventory: `admin`, `debug` (actuator, pprof, `/internal`), `api_docs` (Swagger, GraphiQL), `export`, `backup`, `permission`, `tenant`, `api_key`, `webhook`, `cron`, `account_recovery`, `file_upload`.
