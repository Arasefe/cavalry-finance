# cavalry-finance

A SAML 2.0 demo application styled as a restricted finance portal. Part of the Cavalry SSO demo suite — used alongside `cavalry-hr-portal` and `cavalry-dev-tools` to demonstrate that a single Entra ID login grants access to multiple independent applications.

## Overview

| Property | Value |
|----------|-------|
| Port | 3003 |
| Protocol | SAML 2.0 |
| Identity Provider | Microsoft Entra ID (Cavalry tenant) |
| Entity ID | `https://Cavalry77.onmicrosoft.com/cavalry-finance` |
| ACS URL | `http://localhost:3003/auth/saml/callback` |
| Theme | Navy — restricted financial portal with mock KPIs |

## Prerequisites

- Node.js 18+
- An Entra ID user assigned to the `cavalry-finance` Enterprise Application

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. The `.env` file is pre-configured. No changes needed for local development.

3. Assign your user in Entra ID:
   - Go to **Entra ID → Enterprise Applications → cavalry-finance → Users and groups**
   - Click **Add user/group** and assign yourself

## Running

```bash
npm start
```

Then open `http://localhost:3003` in your browser.

## SSO Demo Instructions

Run all three apps in the suite simultaneously to demonstrate Single Sign-On:

```bash
# Terminal 1
cd ~/Desktop/cavalry-hr-portal && npm start

# Terminal 2
cd ~/Desktop/cavalry-dev-tools && npm start

# Terminal 3
cd ~/Desktop/cavalry-finance && npm start
```

**Demo sequence for students:**
1. Open `http://localhost:3001` — sign in with Entra ID (credentials + MFA)
2. Open `http://localhost:3002` — automatically authenticated
3. Open `http://localhost:3003` — automatically authenticated, notice the "Restricted" warning on the login page
4. **Advanced demo**: Remove a student's user assignment from `cavalry-finance` in Entra ID, have them try to access it — Entra ID will block the SAML assertion even though they are already signed in to the other two apps

## Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /` | Finance Portal landing page with restricted access warning |
| `GET /auth/saml` | Initiates SAML login |
| `POST /auth/saml/callback` | ACS URL — receives SAML assertion |
| `GET /auth/saml/metadata` | SP metadata XML |
| `GET /dashboard` | Authenticated view with mock KPIs and SAML claims |
| `GET /logout` | Destroys local session |

## Entra ID Registration

| Setting | Value |
|---------|-------|
| Enterprise App | `cavalry-finance` |
| Service Principal ID | `3f394561-4a3c-4d79-9940-2c4d4a8f5af2` |
| App Registration ID | `65616dbd-ded0-4006-be94-230418112611` |
| SSO Mode | SAML |
| Tenant | Cavalry (`61afc170-5fe3-4cd5-adaf-95fcfe0b6897`) |

## What This App Teaches

- **User assignment as access control**: `appRoleAssignmentRequired` is enabled — Entra ID will not issue a SAML assertion for this app unless the user is explicitly assigned. This is the IdP-level enforcement of access control.
- **Separation of authentication and authorisation**: SSO handles *who you are* (authentication). User assignment in Entra ID handles *whether you are allowed* (authorisation at the IdP level). The app itself can add further authorisation on top of the claims.
- **Per-app access boundaries**: Being authenticated to HR Portal or Dev Tools does not automatically grant access to Finance — each Enterprise App controls its own user assignments independently
- **The "Restricted" UI pattern**: In real enterprise apps, sensitive portals display access warnings before redirecting to the IdP — this demo shows that pattern
