# Looker OAuth 2.0 PKCE Architecture & Sequence

This reference documents the end-to-end authentication lifecycle, strict `redirect_uri` validation rules, and SAML Just-in-Time (JIT) user provisioning mechanics for Looker's OAuth 2.0 PKCE (`cors_api`) flow.

---

## 1. End-to-End OAuth 2.0 PKCE + Embed URL Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as Browser User
    participant SPA as React / TypeScript SPA
    participant LookerAuth as Looker (/auth & /api/token)
    participant IdP as SAML / OIDC IdP (Optional JIT)
    participant LookerAPI as Looker API 4.0 (/api/4.0/*)

    User->>SPA: Opens application
    SPA->>SPA: Generates PKCE code_verifier & S256 code_challenge
    SPA->>LookerAuth: Redirects to GET /auth (client_id, redirect_uri, code_challenge, scope=cors_api, state)
    alt User not yet logged into Looker (e.g., SAML JIT first login)
        LookerAuth->>LookerAuth: Validates client_id & redirect_uri, saves /auth return URL in session
        LookerAuth->>IdP: Redirects to SAML/OIDC IdP
        IdP-->>LookerAuth: Valid assertion -> JIT provisions Looker user & session
        LookerAuth-->>User: Renders mandatory first-login OAuth consent screen
        User->>LookerAuth: Approves client application
    end
    LookerAuth-->>SPA: Redirects to redirect_uri?code=<auth_code>&state=<state>
    SPA->>LookerAuth: POST /api/token (grant_type=authorization_code, code, code_verifier, redirect_uri)
    LookerAuth-->>SPA: Returns { access_token, refresh_token, expires_in }
    SPA->>LookerAPI: Calls run_inline_query or POST /api/4.0/embed/token_url/me (create_embed_url_as_me)
```

---

## 2. Registering the OAuth Client Application

Register your SPA via the Looker API Explorer (`Admin > Platform > API Explorer` -> `Auth` -> `register_oauth_client_app`) or SDK:

```python
import looker_sdk
from looker_sdk import models40 as models

sdk = looker_sdk.init40()
sdk.register_oauth_client_app(
    client_guid="my-spa-client",
    body=models.WriteOauthClientApp(
        redirect_uri="https://app.example.com/callback",
        redirect_uris=[
            "https://app.example.com/callback",
            "https://staging.example.com/callback",
            "https://localhost:3000/callback",
        ],
        display_name="Analytics Portal SPA",
        description="Browser-based analytics application using OAuth 2.0 PKCE",
        enabled=True,
    ),
)
```

---

## 3. Strict `redirect_uri` Validation & Client Scoping Rules

Looker validates `redirect_uri` during both the authorization request (`GET /auth`, `POST /auth`) and the token exchange (`POST /api/token`):

1. **Exact Character-for-Character Matching (`==`) — Including Loopback Ports**:
   - Looker **does not support wildcards (`*`), globs, regular expressions, Dynamic Client Registration (RFC 7591), or dynamic loopback port matching (RFC 8252 Section 7.3)** in `redirect_uri` or `redirect_uris`.
   - Any difference between the request's `redirect_uri` and a registered URI—including the port on `localhost` or `127.0.0.1`, a trailing slash (`/`), a dynamic subpath (`/callback/report-42`), or inline query parameters—causes Looker to reject the request with `400 Bad Request`.
2. **Application Library (`com.looker.*`) vs. Custom Clients**:
   - Looker reserves the `com.looker.*` `client_guid` prefix for built-in **Admin > Authentication > Manage OAuth Clients > Application Library** entries, whose pre-populated redirect URIs (such as `http://localhost:8080/callback` and `http://127.0.0.1:8080/callback`) are fixed and read-only. If a local or native client requires a different port or callback path, register a separate client under **Custom Clients** (using a `client_guid` that does not start with `com.looker.`).
3. **Handling Dynamic Return Paths Without Wildcards**:
   - **Option A (`redirect_uris` Array)**: Register a finite list of static environment callbacks in `redirect_uris: string[]`.
   - **Option B (OAuth `state` or `sessionStorage`)**: Register a single static callback URI (`https://app.example.com/callback`). Before redirecting to `/auth`, store the user's intended deep-link destination (e.g., `/dashboards/42?region=APAC`) in `sessionStorage` or encode it in the OAuth `state` parameter, then route the user there via React Router after `/api/token` completes.
4. **No Per-Client Model Scopes (`group_id` Enforcement & Token Revocation)**:
   - Setting `group_id` on `register_oauth_client_app` / `update_oauth_client_app` (`WriteOauthClientApp`) restricts *which Looker user group can authenticate using that OAuth client*, not which models or Explores the issued `cors_api` access token can query. Once authenticated, the token inherits the user's full Looker Roles and Model Sets.
   - **Refresh-Token Non-Revocation Caveat**: Looker evaluates `group_id` **only during initial authorization (`/auth`)**—it does **not** re-check `group_id` during `POST /api/token` `grant_type=refresh_token` exchanges. Removing a user from the restricted Looker group (or adding `group_id` to an existing client) does **not** revoke previously issued 30-day refresh tokens or prior app activations. To immediately revoke access for a removed user, call `DELETE /api/4.0/oauth_client_apps/{client_guid}/users/{user_id}` (`deactivate_app_user`); to revoke all issued authorization codes, access tokens, and refresh tokens for all users of the client, call `DELETE /api/4.0/oauth_client_apps/{client_guid}/tokens` (`invalidate_tokens`).
5. **Pre-Authorizing Users (`activate_app_user`)**:
   - In controlled portal onboarding flows, an admin can pre-activate a user for an OAuth client via `POST /api/4.0/oauth_client_apps/{client_guid}/users/{user_id}` (`activate_app_user`) so the user skips the first-login OAuth consent screen.
6. **Token Lifetimes & Refresh-Token Rotation**:
   - **Authorization Codes & Embed Tokens**: Single-use authorization `code` values and `create_embed_url_as_me` (`/api/4.0/embed/token_url/me`) embed tokens expire after **5 minutes**.
   - **Access & Refresh Tokens**: `cors_api` `access_token` values expire after **60 minutes** (`expires_in: 3600`), while `refresh_token` values remain valid for **30 days**. Calling `POST /api/token` with `grant_type=refresh_token` issues a new 60-minute `access_token` and only rotates/returns a new `refresh_token` when the existing `refresh_token` is near expiration (within 2 hours of expiry)—always retain your existing `refresh_token` in client storage if a refresh response omits a new one.

---

## 4. First-Login SAML / OIDC Just-in-Time (JIT) Provisioning Behavior

When a user who has never logged into Looker initiates a CORS OAuth PKCE flow while SAML or OIDC authentication is enabled:
1. Looker validates `client_id` and `redirect_uri` before enforcing session authentication, saving the full `/auth?...` request URL in the session return path.
2. Looker redirects the browser to the SAML/OIDC Identity Provider. Upon receiving a valid assertion on callback, Looker JIT-provisions the user record, assigns groups/roles, and redirects back to `/auth`.
3. Because a newly provisioned user has never authorized the OAuth client application, Looker displays the **interactive OAuth consent screen** on first login. Therefore, the initial OAuth PKCE login must always run in a top-level browser window or popup—never inside a hidden `0x0` iframe.
