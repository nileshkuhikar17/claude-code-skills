# Testing on a device

## Critical gotcha

**Settings → Clear storage and `adb shell pm clear` DELETE the restore key** (the system tells Play
services the app's data was cleared). Testing "restore" that way always shows "no key". Uninstall
also deletes it.

## Same-device restore simulation (works without a second phone)

Debuggable build only. Wipe app files **without** the system data-cleared signal:

```bash
PKG=com.example.app   # debug builds may have a suffix, e.g. .debug
adb shell am force-stop $PKG
adb shell "run-as $PKG sh -c 'cd /data/data/$PKG && rm -rf shared_prefs databases files no_backup app_* cache/* code_cache/*'"
adb shell monkey -p $PKG -c android.intent.category.LAUNCHER 1
```

Quote the whole remote command in double quotes. Unquoted, adb splits `sh -c '…'` and `rm` runs as
the shell user in `/`.

Expected: app opens straight into the signed-in home screen (or the restoring view, then home).

## Real restore

Back up phone A (Google backup + screen lock on, so the key is cloud-backed), factory-reset or use
phone B, restore from backup during setup, install the app, launch. Slow to repeat; do it once
before release.

## Test matrix

| Scenario | Expect |
|---|---|
| Fresh install, never signed in | No key; splash ≤ budget; onboarding |
| Sign in → simulated restore | Zero-tap into home |
| Sign in → sign out → relaunch | Lookup skipped (`restoreKeyCleared`); login screen |
| Sign in → sign out → simulated restore | No key (cleared); login screen |
| Sign in with an excluded role → simulated restore | No key |
| Device offline at launch after simulated restore | Normal flow, key kept; next online launch restores |
| No screen lock → sign in → simulated restore | Works (device-only key) |
| Restore sign-in, then check server | Exactly one key registered for the user (no duplicate) |
| Upgrade from version without the feature, signed in | Key created during upgrade path |
| Emulator / device with old Play services | No calls made, no non-fatals |

## Logs

```bash
adb logcat -s RestoreCredential CredManProvService CredentialProviderPlayServicesImpl
```

- `Connection with Google Play Services was not successful` → GMS version gate failed (device issue).
- `Cleared restore credential successfully!` → clear worked.
- Keep a debug-only tag in the helper that logs each step: "no key", "key found, asking server",
  "server accepted/rejected", "timed out".

## Server side checks

- `https://<rp-id>/.well-known/assetlinks.json` reachable with a **publicly trusted** cert (Let's
  Encrypt *staging* or self-signed certs fail; so does an IP address as RP ID).
- Contains the app's package and the SHA-256 of **every** signing cert in use (debug, upload, Play app signing).
