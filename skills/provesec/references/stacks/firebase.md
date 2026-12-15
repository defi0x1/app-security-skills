# Stack: Firebase

Use when the repo has `firebase.json`, `firestore.rules`, `storage.rules`, `database.rules.json`, `firebase` / `firebase-admin` packages, or Cloud Functions. Clients talk to Firestore, Realtime Database and Storage directly: **security rules are the authorization layer**.

## Discipline

- The web `firebaseConfig` (including `apiKey`) is public by design. It is **not** a finding.
- A service account JSON or Admin SDK credentials in the repo or a client bundle **is** a finding: the Admin SDK ignores rules.
- If rules files are not in the repo (managed only in the console): **Needs validation**. The owner can check them in the console or with the Rules Playground; do not send requests to a live project.
- App Check limits which apps can call the backend; it is hardening, not authorization.

## What to hunt

| Check | It is a finding when | Not a finding |
|---|---|---|
| Open rules | `allow read, write: if true;`, `allow read, write;`, Realtime DB `".read": true` / `".write": true` on private data | Public read-only data such as a product catalog |
| Test-mode rules | `if request.time < timestamp.date(...)`: open to everyone until that date | A date already in the past denies everything (broken, not open) |
| Auth without ownership | `if request.auth != null` on per-user data: every signed-up user reads or writes everyone's documents. Ownership needs `request.auth.uid == userId` (path) or `resource.data.ownerId == request.auth.uid` | Data shared by all signed-in users by design |
| Missing write validation | `allow update/create` without checking `request.resource.data`: a user sets `role: 'admin'`, `balance`, `ownerId` on their own document, and rules or the app trust that field | Rules that restrict changed keys (`diff(resource.data).affectedKeys().hasOnly([...])`) |
| Role from a user-writable field | Rules or functions grant admin from a field the user can write (`get(/users/$(uid)).data.isAdmin` where users can update their own doc) | Custom claims (`request.auth.token.admin`), set only by the Admin SDK |
| Wildcard recursion | `match /{document=**}` with a broad allow overrides narrower rules (any allow wins) | Recursive match that only denies or is admin-only |
| Storage rules | `allow read, write: if true` or `request.auth != null` on user uploads without a per-user path check | Public assets folder |
| Callable / HTTP functions | `onCall` without checking `request.auth` (v2) / `context.auth` (v1) before privileged work; `onRequest` HTTP functions doing privileged work without verifying an ID token (they are public URLs) | Functions that verify auth or a webhook signature first |
| Admin credentials | `serviceAccount*.json`, `private_key` in the repo, or `firebase-admin` imported in client code | Admin SDK in server or Functions code with default credentials |

Severity: open rules or admin credentials exposed: CRITICAL. Auth-without-ownership or role escalation: HIGH. CWE-862 / CWE-284 / CWE-798.

## Commands

```bash
grep -rnE 'if true|allow (read|write|read, write);|request\.time <|request\.auth != null|\{document=\*\*\}' --include=*.rules . 2>/dev/null
grep -rnE '"\.(read|write)" *: *(true|"true")' --include='*.json' . 2>/dev/null | grep -v node_modules
grep -rlE '"type" *: *"service_account"|"private_key" *:' --include='*.json' . 2>/dev/null | grep -v node_modules
grep -rnE 'onCall|onRequest|https\.on(Call|Request)' --include=*.{js,ts} functions/ 2>/dev/null
```

## Verification before reporting

1. Quote the rule and the path it matches; check every other `match` that also covers that path (any `allow` that evaluates true grants access).
2. Name the caller (anyone, any signed-in user) and the documents or files they reach.
3. Confirm the data is private (user documents, messages, uploads).
