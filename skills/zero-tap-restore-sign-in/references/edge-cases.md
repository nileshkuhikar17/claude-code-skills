# Edge cases checklist

Walk every row before calling the work done. For each, state how the code handles it.

## Device / platform

| Case | Expected handling |
|---|---|
| Android < 9 (API 28) | `isSupported()` false → no create, no lookup, no clear |
| Play services missing / < 24.22 / disabled / updating (Huawei, de-Googled, stale devices) | GMS gate in `isSupported()`; nothing is called |
| Play services new enough but restore API disabled (status 17, `API_DISABLED`) | Treat as "no key", don't report. Optional: remember "unsupported" in prefs; clear that flag on app update so a later GMS update is picked up |
| No screen lock / Google backup off | Create falls back to device-only key (`isCloudBackupEnabled=false`). Key then survives reinstall on the **same** device only, not cloud restore |
| Work profile / secondary user | Keys are per user profile; restore on another profile finds nothing — expected |
| Multiple Google accounts | Block Store is per device user, not per Google account; don't assume an account link |
| Device offline at launch | Skip lookup (server verify impossible) → normal flow; the key stays for next launch |
| Play services slow on cold start | Lookup capped by splash budget; see `startup-performance.md` |

## Account lifecycle

| Case | Expected handling |
|---|---|
| New user, fresh install, no key | Lookup returns no key quickly → onboarding; splash never held beyond budget |
| Restored user, key in cloud backup | Lookup finds key → show "restoring" UI → server verify → existing post-login pipeline |
| Uninstall + reinstall on same device | Uninstall deletes the key → no zero-tap; normal login. (A cloud-backed key comes back only through a device restore from backup) |
| App files wiped without the system signal (crash recovery, `run-as` test) | Key survives → zero-tap works |
| App data cleared via Settings / `pm clear` | System deletes the key (data-cleared signal). Expected; don't treat as bug |
| User signs out | Clear key **and** set `restoreKeyCleared=true` + reset `restoreKeyUserId`. Next launch skips lookup |
| Forced re-auth (token expired, 401/403) | Usually **keep** the key (user didn't choose to sign out). Document the decision |
| Remote device removal / "log out other devices" | Clear key on the removed device when it learns of it |
| Account deleted | Clear key; backend must reject that key's verify |
| Account switch (A out, B in) | Clear on A's sign-out; B's login creates a new key. Guard: when create finishes, only record the flag if the **same** user is still signed in |
| Sign-out while create is in flight | Serial executor: clear runs after create, deleting the fresh key |
| Role excluded from keys (e.g. shared accounts) | `isKeyRequired()` checks role; such users never get a key |
| Old app version users already signed in | Create key during the upgrade/migration path, or the first post-upgrade launch, or they never get one |
| Restore sign-in succeeds | Mark key as belonging to that user so "create if needed" doesn't re-register (duplicate register often 500s) |
| Restored user declines / restore fails on server | Fall back to normal login; consider clearing the key if the server says the account is gone, else it is retried every launch |
| Key exists but server rejects it (rotated, TTL expired, account deleted) | Fall back to normal flow; report once; optionally clear key to stop retrying |

## Flow / lifecycle

| Case | Expected handling |
|---|---|
| Activity finishes / rotates during lookup | Callback checks `isFinishing()/isDestroyed()`; result delivered once |
| Timeout fires, then result arrives | Dropped (delivered-once guard). If a key was found late, the user loses zero-tap this launch only — key remains for next launch |
| Key found, then server slow | Extend the wait (separate, longer server timeout) and show a "restoring your account" UI instead of the splash |
| Lookup runs when a known account is signed out on this device | Allowed (user may be restoring) unless `restoreKeyCleared` is set |
| Lookup runs when already signed in | Never — skip entirely |
| Concurrent launches (task restarted) | Serial executor serialises lookups; delivered-once guard per launch |
| Post-login pipeline expects login provider | Server must return the account's original login provider; don't invent a new "restore" provider value (code branching on provider breaks) |
| Restored session skips onboarding | Apply the same defaults onboarding would set (flags, settings) before entering the app |

## Security

| Case | Expected handling |
|---|---|
| Shared devices / shared accounts | Don't create keys for them |
| Clear fails on sign-out | Local `restoreKeyCleared` flag blocks lookup on this device; report the failure |
| Server response leaks secrets (password hash etc.) | Flag to backend; don't persist unused fields |
| Login options endpoint is unauthenticated | Expected (user has no session yet); server must bind `requestId`/challenge to the verify call and expire it |
