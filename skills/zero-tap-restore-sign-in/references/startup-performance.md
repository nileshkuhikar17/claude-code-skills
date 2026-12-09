# Startup time

The lookup runs on the launcher screen, so it is on the cold-start path of every fresh install.
Goal: users with no key (almost everyone) pay ~nothing; restored users get zero-tap.

## Rules

1. **Run the lookup only when a restore is possible.** Fresh install (not onboarded) or a known
   account that is signed out. Never when already signed in. Skip when `restoreKeyCleared` is set, when offline,
   and when `isSupported()` is false (API < 28 or Play services < 24.22).
2. **Probe locally before any network call.** Ask Credential Manager for the key with a throwaway
   random challenge (`{"challenge":"<base64url 32 bytes>"}`). No key → done, no server call. Only
   when a key exists fetch real login options from the server and ask again with them. This keeps
   the common path network-free.
3. **Two budgets, not one:**
   - *Lookup budget* (splash hold): default **1 s**. Splash stays up via
     `SplashScreen.setKeepOnScreenCondition(() -> isCheckingRestoreKey)`; when the budget expires,
     deliver "not restored" and continue.
   - *Server budget*: once a key is found, cancel the lookup timer, show a "restoring your account"
     view, and allow e.g. **15 s** for login options + verify.
4. **Bound every Credential Manager call** (e.g. 10 s) with a `CancellationSignal` cancelled on
   expiry, so a stuck Play services frees the serial executor and stops its work.
5. **Don't do other heavy work while the splash is held** — the lookup competes with it for the
   Play services binder and CPU.
6. **Keep the helper class cheap to load**: no static init beyond the executor; create
   `CredentialManager` per call (it's a light wrapper).
7. **Create and clear are off the startup path.** They run on the serial background executor after
   login / sign-out and must not be called from the launcher.

## Choosing the lookup budget

Google publishes no latency figure. Rough expectations (estimates, not measurements):
- Play services warm: a few hundred ms.
- Play services cold (first launch after boot/restore, low-RAM device, GMS updating): 1–3 s.
- > 10 s: GMS stuck/limited; treat as no key.

A restored phone is often a cold-GMS case, so a 1 s budget can miss some genuine restores. Measure
before changing it:

```java
long start = SystemClock.elapsedRealtime();
boolean hasKey = hasRestoreCredential(context);
long tookMs = SystemClock.elapsedRealtime() - start;
Crash.setKey("restore_lookup_ms", tookMs);       // your crash reporter's custom key
Crash.setKey("restore_lookup_found", hasKey);
// or an analytics event with tookMs bucketed
```

Then pick the budget from the distribution (e.g. p95 of lookups that found a key). A late result
after the budget is dropped, but the key stays, so the user gets zero-tap on a later launch only if
they haven't signed in manually by then.

## Verifying startup impact

- `adb shell am start -W -n <pkg>/<launcher>` on a fresh install with and without a key; compare `TotalTime`.
- Perfetto / `android-profiler` skill for a cold-start trace if the hold looks longer than budget.
- Check the splash is released on: no key, timeout, offline, unsupported device.
