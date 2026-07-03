# Google OAuth Learning Demo

## Overview

A minimal FastAPI web app whose sole purpose is teaching Google OAuth 2.0 / OpenID Connect by implementing the authorization-code flow **by hand** — no OAuth library. The app has exactly one feature: a "Sign in with Google" button that walks through the full modern flow (state, PKCE, code exchange, ID-token verification) and lands on a page showing the user's Google name, email, and profile picture. Every step of the protocol lives in code you wrote and can read, so when you meet OAuth at a job, you'll know what's happening under the library abstractions.

## Goals

- Understand the authorization-code flow end to end: redirect construction → user consent → callback → token exchange → identity
- Implement CSRF protection with the `state` parameter
- Implement PKCE (`code_verifier` / `code_challenge` with S256)
- Verify the ID token's JWT signature against Google's published public keys (JWKS) rather than trusting it blindly
- Keep the code small and heavily commented — it should read like a tutorial
- Set up a real Google Cloud OAuth client (consent screen, credentials, redirect URI) — that setup is itself job-relevant knowledge

## Non-Goals

- No database or user accounts — identity lives in a session cookie only
- No calling of Google APIs beyond identity (no Calendar/Drive access)
- No refresh tokens in the main build (documented stretch goal)
- No production deployment — runs on `localhost` only
- No frontend framework — plain server-rendered HTML

## User Experience

The app runs locally at `http://localhost:8000` with three pages/routes from the user's point of view:

1. **Home page (`/`)** — If not signed in: a bare page with a single "Sign in with Google" button. If signed in: redirect straight to the profile page.
2. **The Google consent screen** — Clicking the button sends the user to `accounts.google.com` to pick an account and approve sharing basic profile and email. The URL we construct to get there (with `client_id`, `redirect_uri`, `scope`, `state`, and `code_challenge`) is the heart of the lesson.
3. **Profile page (`/profile`)** — After Google redirects back to the callback and the token exchange succeeds: Google profile picture, name, and email, plus a "Sign out" button. As a learning aid, the page also shows a **debug panel** with the raw ID-token claims (issuer, audience, expiry, subject ID).

**Sign out** clears the session cookie and returns to the home page. It does *not* revoke anything at Google — signing in again is instant since Google remembers the consent.

**Error handling, UX-side:** cancelling on Google's consent screen, or a failed `state` check, lands back on the home page with a readable error message rather than a stack trace — each failure mode teaches a different thing that can go wrong in the flow.

## Technical Approach

**Stack & dependencies** — deliberately tiny:

- **FastAPI + Uvicorn** — the web app
- **httpx** — making the token-exchange request to Google ourselves (the "no OAuth library" part)
- **Jinja2** — the HTML templates
- **Starlette's `SessionMiddleware`** — signed session cookie (stores the state/verifier during the flow, and identity after it)
- **PyJWT + cryptography** — ID-token verification. We fetch Google's JWKS (public keys) ourselves and check the claims (`iss`, `aud`, `exp`) explicitly in our code, but the raw RSA signature math goes through PyJWT — hand-rolling RSA is a cryptography lesson, not an OAuth one.

**Configuration** — `client_id` and `client_secret` come from a `.env` file (git-ignored), loaded with `pydantic-settings`. A `.env.example` and a README section walk through creating the OAuth client in Google Cloud Console.

**The flow, mapped to routes:**

1. `GET /login` — generate `state` + PKCE `code_verifier`, stash both in the session, build the Google authorization URL by hand, redirect.
2. `GET /auth/callback` — Google redirects here with `?code=...&state=...`. Verify `state` matches the session, then POST to Google's token endpoint with the `code` + `code_verifier`. Get back an ID token, verify it, store the claims in the session.
3. Everything else reads identity from the session cookie — no further Google calls.

**Key decision:** no database. The session cookie *is* the user store. This keeps the project focused on the protocol, and it's honest about what OAuth login gives you: verified claims, nothing more.

## Key Components

```
google-oauth-demo/
├── .env.example          # template: GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, SESSION_SECRET
├── README.md             # setup guide incl. Google Cloud Console walkthrough
├── requirements.txt
├── app/
│   ├── main.py           # FastAPI app, session middleware, routes: /, /profile, /logout
│   ├── config.py         # pydantic-settings loading .env
│   ├── oauth.py          # ★ the lesson: build_auth_url(), exchange_code(), PKCE helpers
│   ├── tokens.py         # ★ fetch Google JWKS, verify ID token signature + claims
│   └── templates/
│       ├── home.html     # sign-in button (+ error message slot)
│       └── profile.html  # name/email/picture + ID-token debug panel
```

- **`oauth.py`** is the heart. No framework code — pure functions that construct the authorization URL (assembling `client_id`, `redirect_uri`, `scope=openid email profile`, `state`, `code_challenge`) and perform the token exchange via httpx. Heavily commented, each parameter explained inline and linked to the relevant spec section.
- **`tokens.py`** is the second lesson: fetch Google's OpenID discovery document, get the JWKS URI from it, verify the JWT signature with the matching key, then explicitly assert `iss == accounts.google.com`, `aud == our client_id`, and `exp` is in the future — with a comment explaining what attack each check prevents.
- **`main.py`** stays thin — routes wire the session to those two modules, so protocol logic never tangles with FastAPI specifics.
- **README** doubles as the tutorial: Google Cloud setup with exact console steps, then a "follow the flow" section tracing one login through the code file by file.

## Open Questions

- **Discovery document vs. hardcoded endpoints** — Google publishes its authorization/token/JWKS URLs in a discovery document (`/.well-known/openid-configuration`). Fetching it at startup is more "correct" OIDC; hardcoding the three URLs is simpler. Lean: fetch it, since it's ~5 lines and teaches that discovery exists. Decide during implementation.
- **What to do when the ID token fails verification** — reject and show the error (honest), or also log the raw token so it can be inspected in jwt.io-style tooling? Probably both, since inspecting a real token is great learning.

## Stretch Goals

In rough order of value:

1. **Refresh tokens** — add `access_type=offline`, store the refresh token, add a route that exchanges it for a fresh access token.
2. **Call a real Google API** — use the access token against the `userinfo` endpoint or Calendar API to see scopes in action.
3. **Swap in Authlib** — reimplement the flow with the library on a branch and diff it against the hand-rolled version to see what libraries buy you.
4. **Token revocation** — a "disconnect" button that calls Google's revoke endpoint, so sign-in prompts for consent again.

---
*Generated via /brainstorm on 2026-07-03*
