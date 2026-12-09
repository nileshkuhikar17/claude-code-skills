# Backend contract and pitfalls

Do not implement backend code; agree this contract with the backend team and hand them the checklist.

## Endpoints (4)

| Call | Auth | Request | Response |
|---|---|---|---|
| register/options | user session | — | `PublicKeyCredentialCreationOptionsJSON` (often wrapped in `{"publicKey": {...}}`) |
| register/verify | user session | `{"registrationResponseJson": <CreateRestoreCredentialResponse.getResponseJson() as JSON object>}` | 2xx on stored |
| login/options | none | `{}` | `{"requestId": "...", "options": <PublicKeyCredentialRequestOptionsJSON, possibly as a JSON string wrapping {"publicKey":{...}}>}` |
| login/verify | none (+ `requestId`) | `{"authenticationResponseJson": <RestoreCredential.getAuthenticationResponseJson() as JSON object>, ...same device/account payload as normal login}` | **Same shape as the normal login response**, so the existing post-login pipeline consumes it unchanged |

Client tips:
- Send WebAuthn payloads as untyped JSON objects (your JSON library's tree type), not re-modelled classes, so no field is dropped.
- Validate options before calling Credential Manager: creation needs `challenge`, `rp`, `user`; request needs `challenge`.
- Handle the "JSON string containing JSON" wrapper explicitly if the server double-encodes.
- One `requestId` per sign-in attempt; don't reuse across attempts.

## Checklist for the backend team

1. **RP ID is a registrable domain**, never an IP, and serves `/.well-known/assetlinks.json` over a
   publicly trusted TLS cert, listing the package and all signing-cert SHA-256s. Separate test and
   production RP IDs if they are different domains.
2. **Duplicate registration**: registering again for a user who already has a key must **replace**
   the old key (or succeed idempotently), not 500. Happens on re-login after sign-out.
3. **Multiple devices**: allow several active keys per user (one per device), not 1:1.
4. **Orphans and TTL**: uninstall / data clear never notifies the server. Expire unused keys by
   policy, and keep keys valid long enough to survive the user signing out of the *old* phone
   during the transition.
5. **Distinguish restore keys from passkeys** in storage; never show them in a passkey management UI;
   no user verification required for them.
6. **login/verify returns the account's original login provider** (email, Google, …). The client
   must not invent a new "restore" provider value — code that branches on provider breaks.
7. **Don't leak secrets** in the login response (password hashes etc.).
8. **requestId / challenge**: single use, short expiry, bound to the verify call.
9. **Account deleted / disabled**: verify must fail cleanly (4xx), and ideally tell the client so it
   can clear the key.
10. Same device/account payload as normal login, so server-side device limits and analytics behave
    the same.
