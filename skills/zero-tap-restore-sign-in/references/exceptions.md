# Exceptions and Crashlytics triage

Verified against `androidx.credentials:credentials-play-services-auth:1.6.0` sources
(`CredentialProviderPlayServicesImpl`, `blockstore/*RestoreCredentialController`). Re-check the
library source after upgrading — the mapping and messages are implementation details.

## How errors are produced

1. **Version gate (before Play services is called).** `CredentialProviderPlayServicesImpl` calls
   `GoogleApiAvailability.isGooglePlayServicesAvailable(ctx, 242200000)`. If not `SUCCESS`
   (missing, too old, disabled, updating) it fails immediately with a `*ProviderConfigurationException`
   whose message is the misleading **"… no provider dependencies found - please ensure the desired
   provider dependencies are added"**. The dependency is fine; the device's Play services is not.
2. **Block Store call fails.** `ApiException` is mapped by status code. Almost everything unknown
   becomes `*UnknownException` with the status code only in the message.
3. **No answer.** Play services never calls back (cold start, updating, background limits). Only your
   own timeout catches this.

## Matrix

Category meaning: **Expected** = normal outcome, debug log only. **Environment** = device can't do it,
don't report as non-fatal (optionally a Crashlytics custom key / counter). **Real** = report.

### Get (lookup / sign-in)

| Exception | Cause | Category | Action |
|---|---|---|---|
| `NoCredentialException` | No key on device | Expected | Continue normal flow |
| `GetCredentialProviderConfigurationException` ("no provider dependencies found") | Play services < 24.22 / missing / disabled | Environment | Prevent with `isSupported()` GMS gate |
| `GetCredentialUnknownException` msg contains `API_DISABLED` / "is not available on this device" (status 17) | Play services new enough but Block Store restore API disabled on device | Environment | Don't report; optionally remember "unsupported" (see edge cases) |
| `GetCredentialUnknownException` "internal service had a failure" | Block Store internal failure | Real (transient) | Report; fall back to normal flow |
| `GetCredentialUnknownException` other status | Unmapped status | Real | Report (message has status code) |
| Your `TimeoutException` during **local lookup** | Play services slow | Environment | Treat as "no key"; cancel signal; don't report (track duration instead) |
| Your `TimeoutException` during **sign-in after a key was found** | Play services stalled mid-restore | Real | Report — a restored user lost zero-tap |
| `GetCredentialCancellationException` | Your cancel signal fired | Expected | Ignore |
| `IllegalArgumentException` building `GetRestoreCredentialOption` | Bad request JSON | Real (bug) | Report |

### Create

| Exception | Cause | Category | Action |
|---|---|---|---|
| `E2eeUnavailableException` | No Google backup / no screen lock | Expected | Retry once with `isCloudBackupEnabled=false` |
| `CreateRestoreCredentialDomException` | Server options not valid WebAuthn (RP ID, user.id, challenge) | Real (backend) | Report with message; check RP ID & assetlinks |
| `CreateCredentialProviderConfigurationException` | Play services too old | Environment | Prevent with GMS gate |
| `CreateCredentialUnknownException` API_DISABLED / status 17 | Feature disabled on device | Environment | Don't report |
| `CreateCredentialUnknownException` other | Internal / unmapped | Real | Report |
| `IllegalArgumentException` | Empty/invalid JSON, missing `user.id` | Real (bug/backend) | Report |
| Timeout | Play services slow | Real-ish | Report; next login retries (flag not set) |

### Clear

| Exception | Cause | Category | Action |
|---|---|---|---|
| `ClearCredentialProviderConfigurationException` | Play services too old → no key could exist | Environment | Prevent with GMS gate |
| `ClearCredentialUnknownException` | Internal failure | Real | Report. **Security-relevant**: key may survive sign-out; local `restoreKeyCleared=true` flag still blocks the next lookup on this device |

## Classification helper (Java sketch)

```java
private static boolean isEnvironmentError(@Nullable Throwable e) {
    boolean result = false;
    if (e instanceof GetCredentialProviderConfigurationException
            || e instanceof CreateCredentialProviderConfigurationException
            || e instanceof ClearCredentialProviderConfigurationException) {
        result = true;
    } else if (e instanceof GetCredentialUnknownException || e instanceof CreateCredentialUnknownException) {
        String message = e.getMessage();
        // Library 1.6.0 has no typed exception for "restore API disabled on this device".
        result = message != null && message.contains("API_DISABLED");
    }
    return result;
}
```

String matching is a deliberate trade-off: if a future library changes the wording, the noise comes
back; nothing breaks. Re-verify on library upgrades.

## Triage recipe for a new non-fatal

1. Identify the call path from the stack (`requestGet…` from lookup vs sign-in, create, clear).
2. Obfuscated type (e.g. `v03`)? Look at the message text and find it in the library source
   (`find ~/.gradle/caches -name "credentials-play-services-auth-*-sources.jar"`, unzip, grep).
3. Classify with the matrix. If "Environment", fix the classification/gate, not the symptom.
4. Check whether user impact exists: did it happen **after** a key was found? Only then did a user lose zero-tap.
