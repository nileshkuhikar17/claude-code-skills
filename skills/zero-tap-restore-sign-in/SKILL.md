---
name: zero-tap-restore-sign-in
description: Production playbook for Android Restore Credentials (zero-tap sign-in after device restore) with androidx.credentials. Use when adding, reviewing, hardening or debugging restore keys in any Android app — choosing create/clear points, the launch-screen lookup, splash/startup budget, Play services version gating, exception handling and Crashlytics noise (GetCredentialProviderConfigurationException "no provider dependencies found", API_DISABLED status 17, Credential Manager timeouts), on-device testing, and backend contract pitfalls. Complements the generic `restore-credentials` skill (API basics); this one covers the edge cases learned shipping it.
---

# Zero-tap restore sign-in (production playbook)

Restore Credentials lets a user who restores an app onto a new phone (or reinstalls) be signed in
with no input. The API calls themselves are simple; what goes wrong in production is everything
around them: when keys are created and cleared, what the launch screen waits for, which errors are
"normal", and what the backend assumes.

If the generic `restore-credentials` skill is available, use it for API basics (request/response
types, WebAuthn JSON). Use **this** skill for design decisions, hardening and debugging.

## Before writing code: answer these with the user

1. **Which accounts get a key?** All signed-in users, or only some roles? Accounts that several
   people share should not get one: a key lets anyone restoring a phone in.
2. **Where are keys created?** List every "user just became signed in" point (login, registration,
   social login, migration/upgrade of already-signed-in users). Avoid creating on a heavy home
   screen if the team is sensitive about its load time — creation is background work, but it still
   hits the network and Play services.
3. **Where are keys cleared?** Every explicit sign-out, remote device removal, account deletion,
   "wipe user data" helper. Decide deliberately which forced re-auth paths (token expiry, 401/403)
   **keep** the key — usually they should, since the user did not choose to sign out.
4. **`allowBackup` value?** `false` → Tier 2 (launcher) only. `true` → Tier 1 (`BackupAgent`) + Tier 2.
   Never change `allowBackup` as part of this work.
5. **Backend ready?** Needs WebAuthn register/login endpoints, a valid RP ID (a domain, never an IP)
   with `assetlinks.json` served over a publicly trusted cert. See `references/backend-contract.md`.
6. **Startup budget:** how long may the splash wait for a key on a fresh install? Default 1 s.

## Architecture (copy this shape)

- **One helper class** owning create / lookup+sign-in / clear, with **one serial background
  executor** so a clear queued during an in-flight create always runs after it.
- **One server-API class** for the 4 relying-party calls (register options, register verify,
  login options, login verify). Any failure ends as "not restored" / "key not created"; never crash
  the launch.
- **Launcher activity** runs the lookup *only* when a restore is possible (fresh install or
  a known account that is signed out), holds the splash via `setKeepOnScreenCondition`, and hands the
  server session to the **existing** post-login pipeline (don't build a second one).
- **Local flags** (preferences): `restoreKeyUserId` (key already created for this user → skip) and
  `restoreKeyCleared` (user signed out on this device → skip lookup next launch).

Template with all hardening applied (Java, with Kotlin notes): `references/reference-implementation.md`.

## Non-negotiable rules

- `isSupported(context)` = API 28+ **and** `GoogleApiAvailability.isGooglePlayServicesAvailable(context, 242200000) == SUCCESS`.
  Credential Manager does not quietly no-op on old Play services; it fails every call. Gate create,
  lookup **and** clear on this.
- `GetRestoreCredentialOption` alone in its `GetCredentialRequest` — never combined with other options.
- Create with `isCloudBackupEnabled=true`; on `E2eeUnavailableException` retry with `false`.
- Clear with `ClearCredentialStateRequest(TYPE_CLEAR_RESTORE_CREDENTIAL)`. A plain
  `ClearCredentialStateRequest()` does **not** remove restore keys.
- Every Credential Manager call gets a bounded wait **and** a `CancellationSignal` that is cancelled
  when the wait expires.
- Classify errors (expected / environment / real) before reporting. Only real failures go to
  Crashlytics as non-fatals; see `references/exceptions.md`.
- Never block the main thread; deliver the sign-in result to the main thread **exactly once**
  (result or timeout, whichever first) and check `isFinishing()/isDestroyed()` before touching UI.
- Hold only the application context in the helper; the activity context is needed only for `getCredential`.
- After a restore sign-in, record the key as already belonging to that user so the post-login
  "create if needed" does not register a second key (servers often 500 on duplicate registration).

## Workflow

1. Read `references/lessons-learned.md`. Answer the questions above; write the decisions down (create points, clear points, kept-on-re-auth paths).
2. Add deps `androidx.credentials:credentials` + `credentials-play-services-auth` (≥ 1.5.0; 1.6.0 verified).
3. Implement the helper + server API from `references/reference-implementation.md`, adapted to the
   project's conventions (language, async style, error handling, networking and JSON libraries,
   naming, where constants and preferences live).
4. Wire create / clear / launcher lookup. Grep every sign-out and data-wipe path; list them in the report.
5. Apply the startup rules in `references/startup-performance.md`.
6. Walk every row of `references/edge-cases.md` and state how the code handles it.
7. Test on a real device with `references/testing.md` (the restore case **cannot** be tested with
   "Clear data" — that deletes the key).
8. Hand the backend checklist in `references/backend-contract.md` to the user.

## Reference files

| File | Read when |
|---|---|
| `references/lessons-learned.md` | **First**, before designing — decisions, mistakes and production non-fatals from a shipped implementation |
| `references/reference-implementation.md` | Writing or reviewing the helper, server API and launcher wiring |
| `references/exceptions.md` | Handling errors, triaging a Crashlytics non-fatal from this feature |
| `references/edge-cases.md` | Design review, before calling the work done |
| `references/startup-performance.md` | Launcher/splash wiring, cold-start budget, timeouts |
| `references/testing.md` | On-device verification and debugging |
| `references/backend-contract.md` | Agreeing the API with backend, debugging server rejections |
