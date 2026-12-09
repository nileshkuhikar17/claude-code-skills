# Lessons learned (from a shipped implementation)

Decisions and mistakes from building zero-tap restore in a production Android app, in roughly the
order they came up. Read before starting; most are cheap to get right up front and costly later.

## Process

- **Commit early.** The first full client implementation was lost from an uncommitted working tree
  and had to be rebuilt the same day. Commit or save a patch (`git diff > ~/feature.patch`) at each
  working milestone.
- **Start with a mock server only if the backend isn't ready**, behind the same class the real one
  will use. When the real endpoints landed, the mock was deleted outright; an interface + provider
  "swap point" built for the mock was collapsed back into one concrete class because it added a
  layer with a single implementation. Don't build the swap layer "for later".
- **Match the host project's conventions before writing code**, not after review. A first version
  written in its own style (separate API interface, raw JSON, its own error handling and naming)
  needed a full day of rework in review. Before starting, read an existing network call and an
  existing background task in the project and copy their shape: where endpoints are declared, how
  request/response models are written, how failures are signalled, naming, and where constants and
  preferences live. Keep WebAuthn payloads as untyped JSON objects inside those models so no field
  is dropped.
- **Language and async style are the team's call.** The implementation was rewritten once in a
  different language/async style and reverted the same day. Ask which language and async mechanism
  to use before writing code, and don't add new async libraries to the project for this feature.

## Design decisions

- **Tier 2 only when `allowBackup="false"`.** No `BackupAgent`; don't change `allowBackup`.
- **Create points were chosen explicitly** with the product owner: the main login/registration
  completion and the app-upgrade path (to cover users already signed in before the feature shipped).
  Excluded: the slow home screen (the team did not want any risk to its load) and secondary
  sign-in screens. Guard with a per-user "key created" flag so it runs once.
- **Keys only for roles that should get them.** Accounts that can be shared between people never
  get a key (role check in `isKeyRequired`).
- **Clear points:** every explicit sign-out entry point, remote device removal, the "wipe user
  data" helper, background paths that sign the user out, and "use another account" on the restore
  screen. **Forced re-authentication paths (e.g. token expiry) keep the key** on purpose.
- **No new login-provider value for restore.** The server returns the account's original provider
  (email/Google/…), because code that branches on the login provider would silently fall through
  for a new value. Until the server sent it, the client used a safe default.
- **Hand the server session to the existing post-login flow** (whatever normal login runs after the
  server responds); don't duplicate it. Apply the defaults onboarding would have set,
  since restore skips onboarding.
- **One full-screen "restore account" view** reused by the launch screen (searching) and the login
  screen (setting up / retry / use another account), so the user sees one continuous screen.
  Disable the transition animation between the two screens.
- **`markRestoredUser` after a restore sign-in**, otherwise the post-login "create if needed"
  registers a second key and the server's register/options returned 500 for an already-registered user.
- **Skip lookup when the key was cleared on this device** (`restoreKeyCleared` flag) and when
  offline — both mean it cannot succeed.
- **Local probe before server call** (throwaway challenge) so the common no-key launch makes no
  network request and the splash is released quickly.

## Backend / infrastructure surprises

- **IP address used as RP ID** on the test server → invalid; WebAuthn needs a domain.
- **Let's Encrypt *staging* certificate** on the test domain → "Trust anchor for certification path
  not found" for API calls and assetlinks verification. Fix is a production cert on the server, not
  an app network-security-config change (never ship a bundled staging root).
- Login options came back as a **JSON string** wrapping `{"publicKey": {...}}`; register options
  as an object under `publicKey`. Unwrap explicitly and validate `challenge` / `rp` / `user`.
- login/verify needed the `requestId` from login/options as a header plus the normal login device
  headers, and a body with the same device/account payload as normal login.
- Login response **leaked a password hash** and lacked the login provider — both reported to backend.
- Register/verify returned a plain-text body → treat any 2xx as success; don't parse the body.

## Testing surprises

- **"Clear data" / `pm clear` deletes the key** (system data-cleared signal). Same-device restore
  test = force-stop + delete app files via `run-as` (see `testing.md`). The key survives that.
- Some OEM builds (e.g. Realme) block `pm clear` unless Developer options → "Disable permission
  monitoring" is on.
- Quote the whole `adb shell "run-as … sh -c '…'"` command or `rm` runs in `/` as the shell user.

## Production non-fatals after release (and the fixes)

1. `GetCredentialProviderConfigurationException: getCredentialAsync no provider dependencies found`
   — misleading text; the device's Play services is older than 24.22 / missing. The original
   `isSupported()` checked only API ≥ 28 and *assumed* Credential Manager would no-op on old GMS.
   **Fix:** add the `GoogleApiAvailability` version check to `isSupported()`; gate create/get/clear.
2. `GetCredentialUnknownException: … unsupported status code … 17 … API_DISABLED` — GMS new enough
   but the restore API is disabled on the device. No typed exception. **Fix:** classify as
   environment error (message contains `API_DISABLED`), don't report.
3. `TimeoutException: Credential Manager call timed out` from the local probe — Play services took
   > 10 s. Users unaffected (splash already released after 1 s) but it was reported as an error and
   the request was never cancelled. **Fix:** treat a probe timeout as "no key", pass and cancel a
   `CancellationSignal`, keep reporting timeouts that happen *after* a key was found. Hidden risk
   found while triaging: a genuinely restored user on a cold Play services that answers after the
   1 s budget silently loses zero-tap that launch — measure lookup duration before tuning the budget.

General rule from these: **every error from this feature was reported as a non-fatal by default,
which flooded Crashlytics with device-environment noise.** Classify first (`exceptions.md`).
