# Reference implementation (hardened)

Shape of a production helper with every fix from `lessons-learned.md` applied. Use the host
project's language, async style, error handling, networking/JSON libraries, naming, constants and
preference storage; the template only fixes the **behaviour** (gating, ordering, timeouts,
cancellation, error classification, deliver-once).

**Language note.** Written in Java, where Credential Manager's callback API is waited on from one
serial background thread (latch + executor). In Kotlin, use the `suspend` Credential Manager calls
inside `withTimeoutOrNull`, serialise create/lookup/clear with a `Mutex` (or a single-threaded
dispatcher), and let coroutine cancellation replace the `CancellationSignal`. The behaviour must stay
the same.

Placeholders: `AuthPrefs` (session/user prefs), `RestorePrefs` (feature flags), `Crash.report(e)`
(non-fatal reporting), `RestoreServerApi` (the 4 server calls, see `backend-contract.md`).

## Dependencies

```groovy
implementation "androidx.credentials:credentials:1.6.0"
implementation "androidx.credentials:credentials-play-services-auth:1.6.0"
// GoogleApiAvailability comes from play-services-base (usually already transitive via play-services-auth)
```

## Constants

```java
static final int  MIN_GMS_VERSION              = 242200000; // = library MIN_GMS_APK_VERSION_RESTORE_CRED
static final long LOOKUP_BUDGET_MILLIS         = 1000;      // splash hold for the local probe
static final long SERVER_BUDGET_MILLIS         = 15000;     // after a key is found
static final long CALL_TIMEOUT_SECONDS         = 30;        // create / clear
static final long GET_TIMEOUT_SECONDS          = 10;        // each getCredential
static final int  PROBE_CHALLENGE_BYTES        = 32;
```

## Helper

```java
public final class RestoreCredentialHelper {

    private static final String TAG = "RestoreCredential";
    // One serial executor: a clear queued during an in-flight create runs after it.
    private static final ExecutorService EXECUTOR = Executors.newSingleThreadExecutor();

    public interface RestoreSignInCallback {
        void onRestoreKeyFound();                         // main thread; show "restoring" UI
        void onRestored(@NonNull RestoreSignInResult r);   // main thread
        void onNotRestored();                              // main thread; continue normal flow
    }

    private RestoreCredentialHelper() {
    }

    /** API 28+ and Play services new enough for Block Store restore credentials. */
    public static boolean isSupported(@NonNull Context context) {
        return Build.VERSION.SDK_INT >= Build.VERSION_CODES.P
                && GoogleApiAvailability.getInstance()
                    .isGooglePlayServicesAvailable(context, MIN_GMS_VERSION) == ConnectionResult.SUCCESS;
    }

    // ---- Create (call after login / registration / upgrade of signed-in users) ----

    public static void createRestoreCredentialIfNeeded(@NonNull Context context) {
        final Context app = context.getApplicationContext();
        if (isSupported(app)) {
            EXECUTOR.execute(() -> createInBackground(app));
        }
    }

    private static void createInBackground(Context app) {
        try {
            if (isKeyRequired(app)) {                         // signed in, allowed role, not created yet for this user
                long userId = AuthPrefs.getUserId(app);
                RestoreServerApi api = new RestoreServerApi(app);
                String options = api.getRegisterOptions();
                String responseJson = isNotEmpty(options) ? createKey(app, options) : null;
                if (isNotEmpty(responseJson) && api.registerKey(responseJson)) {
                    markCreatedIfSameUser(app, userId);       // user may have switched meanwhile
                }
            }
        } catch (Exception e) {
            Crash.report(e);
        }
    }

    @Nullable
    private static String createKey(Context app, String options) {
        String responseJson = null;
        Await<CreateCredentialResponse, CreateCredentialException> cb = requestCreate(app, options, true);
        if (cb.error instanceof E2eeUnavailableException) {   // no backup / screen lock
            cb = requestCreate(app, options, false);          // device-only key
        }
        if (cb.result instanceof CreateRestoreCredentialResponse) {
            responseJson = ((CreateRestoreCredentialResponse) cb.result).getResponseJson();
        } else {
            reportIfReal("Create failed", cb.error);
        }
        return responseJson;
    }

    private static Await<CreateCredentialResponse, CreateCredentialException> requestCreate(Context app, String options, boolean cloud) {
        Await<CreateCredentialResponse, CreateCredentialException> cb = new Await<>();
        CreateRestoreCredentialRequest request = new CreateRestoreCredentialRequest(options, cloud);
        CredentialManager.create(app).createCredentialAsync(app, request, cb.signal, Runnable::run, cb);
        cb.await(CALL_TIMEOUT_SECONDS);
        return cb;
    }

    // ---- Lookup + sign-in (launcher activity, only when a restore is possible) ----

    public static void signInWithRestoreCredential(@NonNull Context activity, @NonNull RestoreSignInCallback callback) {
        final Delivery delivery = new Delivery(callback);
        if (isSupported(activity) && isOnline(activity) && !RestorePrefs.isCleared(activity)) {
            delivery.startTimeout(LOOKUP_BUDGET_MILLIS);
            EXECUTOR.execute(() -> delivery.deliver(signInInBackground(activity, delivery)));
        } else {
            delivery.deliver(null);
        }
    }

    @Nullable
    private static RestoreSignInResult signInInBackground(Context activity, Delivery delivery) {
        RestoreSignInResult result = null;
        try {
            if (hasKeyLocally(activity)) {                    // no network on the common path
                delivery.deliverKeyFound(SERVER_BUDGET_MILLIS);
                RestoreServerApi api = new RestoreServerApi(activity);
                String options = api.getLoginOptions();
                String authJson = isNotEmpty(options) ? getKey(activity, options) : null;
                if (isNotEmpty(authJson)) {
                    result = api.verifyLogin(authJson);
                }
            }
        } catch (Exception e) {
            Crash.report(e);
        }
        return result;
    }

    /** Local probe with a throwaway challenge; its response is never sent anywhere. */
    private static boolean hasKeyLocally(Context activity) {
        boolean hasKey = false;
        long start = SystemClock.elapsedRealtime();
        Await<GetCredentialResponse, GetCredentialException> cb = requestGet(activity, probeRequestJson());
        if (cb.result != null && cb.result.getCredential() instanceof RestoreCredential) {
            hasKey = true;
        } else if (!(cb.error instanceof NoCredentialException) && !(cb.error instanceof TimeoutException)) {
            reportIfReal("Lookup failed", cb.error);           // probe timeout = "no key", not an error
        }
        Crash.setKey("restore_lookup_ms", SystemClock.elapsedRealtime() - start);
        return hasKey;
    }

    @Nullable
    private static String getKey(Context activity, String options) {
        String authJson = null;
        Await<GetCredentialResponse, GetCredentialException> cb = requestGet(activity, options);
        if (cb.result != null && cb.result.getCredential() instanceof RestoreCredential) {
            authJson = ((RestoreCredential) cb.result.getCredential()).getAuthenticationResponseJson();
        } else if (!(cb.error instanceof NoCredentialException)) {
            reportIfReal("Sign-in failed after key found", cb.error); // includes timeouts: a user lost zero-tap
        }
        return authJson;
    }

    private static Await<GetCredentialResponse, GetCredentialException> requestGet(Context activity, String requestJson) {
        Await<GetCredentialResponse, GetCredentialException> cb = new Await<>();
        // GetRestoreCredentialOption must be the only option.
        GetCredentialRequest request = new GetCredentialRequest(Collections.singletonList(new GetRestoreCredentialOption(requestJson)));
        CredentialManager.create(activity).getCredentialAsync(activity, request, cb.signal, Runnable::run, cb);
        cb.await(GET_TIMEOUT_SECONDS);
        return cb;
    }

    private static String probeRequestJson() {
        byte[] challenge = new byte[PROBE_CHALLENGE_BYTES];
        new SecureRandom().nextBytes(challenge);
        return "{\"challenge\":\"" + Base64.encodeToString(challenge, Base64.URL_SAFE | Base64.NO_PADDING | Base64.NO_WRAP) + "\"}";
    }

    /** After a restore sign-in: this key already belongs to the user, don't register another. */
    public static void markRestoredUser(@NonNull Context context, long userId) {
        RestorePrefs.setKeyUserId(context.getApplicationContext(), userId);
        RestorePrefs.setCleared(context.getApplicationContext(), false);
    }

    // ---- Clear (every explicit sign-out / device removal / data wipe) ----

    public static void clearRestoreCredential(@NonNull Context context) {
        final Context app = context.getApplicationContext();
        RestorePrefs.setKeyUserId(app, 0);
        RestorePrefs.setCleared(app, true);                   // blocks lookup even if the clear call fails
        if (isSupported(app)) {
            EXECUTOR.execute(() -> {
                Await<Void, ClearCredentialException> cb = new Await<>();
                ClearCredentialStateRequest request = new ClearCredentialStateRequest(ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL);
                CredentialManager.create(app).clearCredentialStateAsync(request, cb.signal, Runnable::run, cb);
                cb.await(CALL_TIMEOUT_SECONDS);
                reportIfReal("Clear failed", cb.error);
            });
        }
    }

    // ---- Error classification (see exceptions.md) ----

    private static void reportIfReal(String what, @Nullable Exception e) {
        if (e != null && !isEnvironmentError(e) && !(e instanceof GetCredentialCancellationException)) {
            Log.w(TAG, what, e);
            Crash.report(e);
        }
    }

    private static boolean isEnvironmentError(Exception e) {
        boolean result = e instanceof GetCredentialProviderConfigurationException
                || e instanceof CreateCredentialProviderConfigurationException
                || e instanceof ClearCredentialProviderConfigurationException;
        if (!result && (e instanceof GetCredentialUnknownException || e instanceof CreateCredentialUnknownException)) {
            String message = e.getMessage();
            result = message != null && message.contains("API_DISABLED"); // status 17, no typed exception in 1.6.0
        }
        return result;
    }

    // ---- Small helpers (plain Java / Android, no app dependencies) ----

    private static boolean isNotEmpty(@Nullable String value) {
        return value != null && !value.trim().isEmpty();
    }

    /** Needs android.permission.ACCESS_NETWORK_STATE. */
    private static boolean isOnline(Context context) {
        boolean online = false;
        ConnectivityManager cm = (ConnectivityManager) context.getSystemService(Context.CONNECTIVITY_SERVICE);
        if (cm != null && Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            NetworkCapabilities caps = cm.getNetworkCapabilities(cm.getActiveNetwork());
            online = caps != null && caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET);
        }
        return online;
    }

    // ---- Plumbing ----

    /** Callback a background thread waits on; on timeout the request is cancelled. */
    private static final class Await<T, E extends Exception> implements CredentialManagerCallback<T, E> {
        final CancellationSignal signal = new CancellationSignal();
        private final CountDownLatch latch = new CountDownLatch(1);
        volatile T result;
        volatile Exception error;

        @Override public void onResult(T r) { result = r; latch.countDown(); }
        @Override public void onError(@NonNull E e) { error = e; latch.countDown(); }

        void await(long seconds) {
            try {
                if (!latch.await(seconds, TimeUnit.SECONDS)) {
                    signal.cancel();
                    error = new TimeoutException("Credential Manager call timed out");
                }
            } catch (InterruptedException e) {
                signal.cancel();
                error = e;
            }
        }
    }

    /** Delivers the sign-in outcome to the main thread exactly once: result or timeout, first wins. */
    private static final class Delivery {
        private final Handler main = new Handler(Looper.getMainLooper());
        private final RestoreSignInCallback callback;
        private final Runnable timeout = () -> deliverOnMain(null);
        private boolean delivered; // main thread only

        Delivery(RestoreSignInCallback callback) { this.callback = callback; }

        void startTimeout(long ms) { main.postDelayed(timeout, ms); }

        void deliverKeyFound(long serverBudgetMs) {
            main.post(() -> {
                if (!delivered) {
                    main.removeCallbacks(timeout);
                    main.postDelayed(timeout, serverBudgetMs);
                    callback.onRestoreKeyFound();
                }
            });
        }

        void deliver(@Nullable RestoreSignInResult r) { main.post(() -> deliverOnMain(r)); }

        private void deliverOnMain(@Nullable RestoreSignInResult r) {
            if (!delivered) {
                delivered = true;
                main.removeCallbacks(timeout);
                if (r != null) callback.onRestored(r); else callback.onNotRestored();
            }
        }
    }
}
```

## Launcher wiring

```java
private boolean isCheckingRestoreKey;

@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
    SplashScreen splash = SplashScreen.installSplashScreen(this);
    splash.setKeepOnScreenCondition(() -> isCheckingRestoreKey);
    super.onCreate(savedInstanceState);
    // ...
    if (!isOnboarded()) {
        attemptRestore(this::launchOnboarding);          // fresh install: maybe a restore
    } else if (isRestorePossible()) {                    // fresh install, or a known account that is signed out and not blocked
        attemptRestore(this::launchLogin);
    } else {
        launchNormally();                                // signed in: never look up
    }
}

private void attemptRestore(Runnable fallback) {
    isCheckingRestoreKey = true;
    RestoreCredentialHelper.signInWithRestoreCredential(this, new RestoreCredentialHelper.RestoreSignInCallback() {
        @Override public void onRestoreKeyFound() {
            isCheckingRestoreKey = false;
            if (!isFinishing() && !isDestroyed()) showRestoringView();
        }
        @Override public void onRestored(@NonNull RestoreSignInResult result) {
            isCheckingRestoreKey = false;
            if (!isFinishing() && !isDestroyed()) {
                applyOnboardingDefaults();               // restore skips onboarding
                continueWithSession(result);             // hand off to the normal post-login flow
                overridePendingTransition(0, 0);
            }
        }
        @Override public void onNotRestored() {
            isCheckingRestoreKey = false;
            if (!isFinishing() && !isDestroyed()) fallback.run();
        }
    });
}
```

In `continueWithSession`: parse the session, call `RestoreCredentialHelper.markRestoredUser(...)`,
show the same restoring view ("setting up <email>"), then run the normal post-login flow. Offer
"try again" (repeat the post-login setup only) and "use another account" (`clearRestoreCredential`
+ remove the view).

## Server API class

Four calls (blocking or `suspend`, per the project's style). Whatever the project's error style
(null/false, `Result`, exceptions), every failure must end in "not restored" / "key not created",
never a crash:
`getRegisterOptions()`, `registerKey(responseJson)`, `getLoginOptions()` (stores `requestId` on the
instance — one instance per sign-in), `verifyLogin(authJson)` (sends and clears `requestId`, returns
a session only if the response is a valid login). Send the same device/account payload as the
app's normal login. Contract details: `backend-contract.md`.
