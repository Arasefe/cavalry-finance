# cavalry-sso-saml-finance

A Microsoft Entra ID SAML 2.0 demo app themed around a restricted finance portal. Part of the Cavalry SSO demo suite.

**Port:** `3003` · **Protocol:** SAML 2.0 · **Library:** `@node-saml/passport-saml`

---

## Teaching Focus

This app teaches **user assignment as IdP-level access control**.

Students will see:
- That `appRoleAssignmentRequired` is enabled — Entra ID will not issue a SAML assertion for this app unless the user is explicitly assigned
- The difference between authentication (who you are) and authorisation (whether you are allowed into this specific app)
- That being authenticated to HR Portal or Dev Tools does not automatically grant access to Finance
- **Advanced demo:** Remove a student's assignment from this Enterprise App mid-demo — Entra ID blocks the assertion even though they are signed in to the other two apps

---

## Prerequisites

- Node.js 18+
- A Microsoft Entra ID tenant
- An Entra ID user assigned to the `cavalry-sso-saml-finance` Enterprise Application

---

## Overview

| Property | Value |
|---|---|
| Port | `3003` |
| Protocol | SAML 2.0 |
| Identity Provider | Microsoft Entra ID (Cavalry tenant) |
| Entity ID | `https://Cavalry77.onmicrosoft.com/cavalry-finance` |
| ACS URL | `http://localhost:3003/auth/saml/callback` |
| Theme | Navy — restricted financial portal with mock KPIs |

---

## Setup

```bash
npm install
cp .env.example .env
```

Assign your user in Entra ID:
- Go to **Entra ID → Enterprise Applications → cavalry-sso-saml-finance → Users and groups**
- Click **Add user/group** and assign yourself

---

## Run

```bash
npm start
```

Navigate to `http://localhost:3003` and click **Sign in with Microsoft Entra ID**.

---

## Endpoints

| Endpoint | Description |
|---|---|
| `GET /` | Finance Portal landing page with restricted access warning |
| `GET /auth/saml` | Initiates SAML login — redirects to Entra ID |
| `POST /auth/saml/callback` | ACS URL — receives signed SAML assertion |
| `GET /auth/saml/metadata` | SP metadata XML |
| `GET /dashboard` | Authenticated view — mock KPIs and SAML claims |
| `GET /logout` | Destroys local session |

---

## SSO Demo Sequence

```bash
# Terminal 1
cd ~/Desktop/cavalry-sso-saml-hr && npm start

# Terminal 2
cd ~/Desktop/cavalry-sso-saml-devtools && npm start

# Terminal 3
cd ~/Desktop/cavalry-sso-saml-finance && npm start
```

**Demo sequence:**
1. Open `http://localhost:3001` — sign in with Entra ID (credentials + MFA)
2. Open `http://localhost:3002` — automatically authenticated
3. Open `http://localhost:3003` — notice the "Restricted" warning on the landing page; sign in proceeds if the user is assigned
4. **Advanced:** Remove the user's assignment from `cavalry-sso-saml-finance` in Entra ID → have them try to sign in → Entra ID blocks the assertion with `AADSTS50105`

---

## Entra ID Registration

| Setting | Value |
|---|---|
| Enterprise App | `cavalry-sso-saml-finance` |
| Service Principal ID | `3f394561-4a3c-4d79-9940-2c4d4a8f5af2` |
| App Registration ID | `65616dbd-ded0-4006-be94-230418112611` |
| SSO Mode | SAML |
| Tenant | Cavalry (`61afc170-5fe3-4cd5-adaf-95fcfe0b6897`) |

---

## Part of the Cavalry Demo Suite

| App | Port | Protocol | Focus |
|---|---|---|---|
| `cavalry-sso-saml-hr` | 3001 | SAML | SAML claims table |
| `cavalry-sso-saml-devtools` | 3002 | SAML | Raw SAML assertion payload |
| `cavalry-sso-saml-finance` | 3003 | SAML | User assignment access control |
| `cavalry-sso-saml-portal` | 3004 | SAML | SP-initiated SAML flow walkthrough |
| `cavalry-sso-saml-operations` | 3005 | SAML | Session metadata & continuity |
| `cavalry-sso-oidc-finance` | 4001 | OIDC | ID Token claims & JWT structure |
| `cavalry-sso-oidc-hr` | 4002 | OIDC | SSO session reuse & `sid` claim |
| `cavalry-sso-oidc-marketing` | 4003 | OIDC | Scopes, access token vs ID token |
