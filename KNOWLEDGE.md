# OAuth Knowledge Base

A living document for this project. It starts with everything we know going in, and grows as we learn.
New insights, gotchas, and "aha" moments get added to the **Learning Log** at the bottom (and folded
into the relevant section if they correct or extend it).

---

## 1. The big picture: OAuth 2.0 vs OpenID Connect

- **OAuth 2.0** is a protocol for *delegated authorization*: letting an app act on a user's behalf
  against some API ("this app may read my calendar") **without** the user giving the app their password.
- **OpenID Connect (OIDC)** is a thin identity layer *on top of* OAuth 2.0. It adds the **ID token**
  (a signed JWT asserting who the user is) and standard scopes (`openid`, `email`, `profile`).
- "Sign in with Google" is **OIDC**, not plain OAuth. We use the OAuth machinery, but what we actually
  want is the ID token — proof of identity, not API access.
- Common interview point: *OAuth is authorization, OIDC is authentication.* Using a bare OAuth access
  token as "proof of login" is a known anti-pattern (it proves the token works, not who the user is).

## 2. The players (roles)

| Role | In our project |
|------|----------------|
| **Resource Owner** | You, the human with the Google account |
| **Client** | Our FastAPI app (a *confidential* client — it can keep a secret, unlike an SPA) |
| **Authorization Server** | Google (`accounts.google.com`) |
| **Resource Server** | Google's APIs (we barely touch this — identity only) |

## 3. The authorization-code flow, step by step

This is the flow we implement by hand. Numbers map to what you'll see in the code and browser.

1. **User clicks "Sign in with Google"** → our `GET /login` route.
2. **We generate secrets**: a random `state` (CSRF token) and a PKCE `code_verifier`. Both stored
   in the user's session cookie. From the verifier we derive `code_challenge = base64url(sha256(verifier))`.
3. **We redirect the browser** to Google's authorization endpoint with query params:
   `client_id`, `redirect_uri`, `response_type=code`, `scope=openid email profile`, `state`, `code_challenge`, `code_challenge_method=S256`.
4. **Google authenticates the user** (their problem, not ours — this is the whole point) and shows the consent screen.
5. **Google redirects back** to our `redirect_uri` (`GET /auth/callback`) with `?code=...&state=...`.
   The `code` is single-use, short-lived (~minutes), and useless without our client secret + verifier.
6. **We verify `state`** matches what's in the session. Mismatch = possible CSRF/login-injection → reject.
7. **Back-channel token exchange**: our *server* (not the browser) POSTs to Google's token endpoint:
   `code`, `client_id`, `client_secret`, `redirect_uri`, `grant_type=authorization_code`, `code_verifier`.
8. **Google returns tokens**: an `access_token`, an `id_token` (JWT), `expires_in`, and (only if we
   asked for offline access) a `refresh_token`.
9. **We verify the ID token** (see §5) and store its claims in the session. The user is now "logged in."

Key mental model: the **front channel** (browser redirects) is untrusted and observable; the
**back channel** (server-to-server POST) is where secrets travel. The code passes through the dirty
front channel, but it's worthless without the back-channel secrets.

## 4. The three tokens

| Token | Format | Purpose | Lifetime |
|-------|--------|---------|----------|
| **ID token** | JWT (signed, RS256) | Proof of *who the user is*. Consumed by us, never sent to APIs. | ~1 hour, but we only need it once at login |
| **Access token** | Opaque string (for Google) | Sent as `Authorization: Bearer ...` to call Google APIs on the user's behalf | ~1 hour |
| **Refresh token** | Opaque string | Exchanged at the token endpoint for fresh access tokens, no user present | Long-lived; Google only issues it with `access_type=offline`, and often only on the *first* consent |

## 5. Security mechanisms we implement

### `state` — CSRF protection
Random value we generate, stash in the session, and require Google to echo back unchanged.
Prevents an attacker from tricking a victim's browser into completing *the attacker's* login
(session fixation / login CSRF). **Non-negotiable in any real implementation.**

### PKCE (RFC 7636) — code interception protection
`code_verifier` (random secret we keep) → `code_challenge` (its SHA-256, sent up front).
Google binds the auth code to the challenge; at exchange time we must present the original verifier.
So a stolen auth code is useless without the verifier. Originally for mobile apps that can't hold a
client secret; now recommended for **all** clients (OAuth 2.1 makes it mandatory). Always use `S256`,
never `plain`.

### ID token verification — don't trust, verify
A JWT is `header.payload.signature`, each part base64url. Anyone can *decode* it (it's not encrypted);
the signature is what makes it trustworthy. Verification steps, each blocking a specific attack:

1. **Signature** against Google's public keys (JWKS) — blocks forged tokens.
2. **`iss` == `https://accounts.google.com`** — blocks tokens minted by some *other* identity provider.
3. **`aud` == our `client_id`** — blocks a valid Google token issued *to a different app* being replayed
   against us (the classic "token substitution" attack).
4. **`exp` in the future** — blocks replay of expired tokens.

Google's keys rotate, so production code re-fetches the JWKS (respecting cache headers) rather than
pinning keys.

## 6. Google specifics

### Endpoints (all discoverable — see below)
- Discovery: `https://accounts.google.com/.well-known/openid-configuration`
- Authorization: `https://accounts.google.com/o/oauth2/v2/auth`
- Token: `https://oauth2.googleapis.com/token`
- JWKS: `https://www.googleapis.com/oauth2/v3/certs`
- UserInfo: `https://openidconnect.googleapis.com/v1/userinfo`
- Revocation: `https://oauth2.googleapis.com/revoke`

### The discovery document
OIDC providers publish their endpoints + capabilities at `/.well-known/openid-configuration`.
Fetching it (instead of hardcoding URLs) is how generic OIDC client libraries support any provider.
We fetch it at startup as a learning exercise.

### Scopes
`openid email profile` is the identity trio. `openid` is what makes it an OIDC request (triggers the
ID token). API scopes (e.g. `https://www.googleapis.com/auth/calendar.readonly`) are separate and
trigger scarier consent screens.

### Consent-screen behavior worth knowing
- Google **remembers consent** — after the first approval, subsequent logins skip the consent screen.
- `prompt=consent` forces the screen again; `prompt=select_account` forces the account chooser.
- Refresh tokens are typically only issued on first consent (or with `prompt=consent`).

### Useful claims in a Google ID token
`sub` (stable unique user ID — the thing to key a DB on, **not** email), `email`, `email_verified`,
`name`, `picture`, `iss`, `aud`, `exp`, `iat`.

## 7. Google Cloud Console setup (the ops half of the skill)

1. Create a project at console.cloud.google.com.
2. Configure the **OAuth consent screen** (branding + audience): "External" type, add yourself as a
   **test user** while the app is in Testing mode — otherwise your own login gets blocked.
3. Create an **OAuth client ID** of type "Web application".
4. Add the **authorized redirect URI**: `http://localhost:8000/auth/callback` — must match what our
   code sends **exactly** (scheme, host, port, path). `redirect_uri_mismatch` is the #1 beginner error.
5. Copy `client_id` and `client_secret` into `.env` (git-ignored; `.env.example` is the template).

Note: Google allows plain `http` for `localhost` redirect URIs only; anything else requires `https`.

## 8. Common pitfalls

- **`redirect_uri_mismatch`** — the URI in the code and the console differ by even one character.
- **Trusting a decoded-but-unverified JWT** — decoding ≠ verifying; the signature check is everything.
- **Skipping the `aud` check** — a valid Google token for *another app* would pass signature + issuer checks.
- **Keying users on `email` instead of `sub`** — emails can change and (on some providers) be unverified.
- **Putting `client_secret` in frontend code or git** — it's called a secret for a reason.
- **Expecting a refresh token on every login** — Google usually sends it only on first consent with `access_type=offline`.
- **Access token as login proof** — see §1; that's what the ID token is for.

## 9. Glossary

- **Auth code**: short-lived, single-use voucher exchanged for tokens on the back channel.
- **Bearer token**: token where possession = power; anyone holding it can use it (hence TLS everywhere).
- **Claims**: the key-value assertions inside a JWT payload.
- **Confidential vs public client**: can it keep a secret? Server app = confidential; SPA/mobile = public.
- **JWKS**: JSON Web Key Set — a provider's published public keys for verifying its JWTs.
- **JWT**: JSON Web Token — signed (not encrypted) `header.payload.signature` structure.
- **Front/back channel**: browser redirects vs direct server-to-server HTTP.

---

## Learning Log

New entries go here as we build, dated, newest first. If an entry corrects something above, fix the
section too.

- **2026-07-03** — Project started. Knowledge base seeded from the design phase (see `docs/design.md`).
