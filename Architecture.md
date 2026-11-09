# Architecture

## The big picture

```
 Browser
   │  same-origin requests, httpOnly session cookies (no tokens in the browser)
   ▼
 web/  Next.js (App Router)  ──────── sign-in: Authorization Code + PKCE ───────►  Keycloak (realm "gavel")
   │  /api/v1/* proxy adds the access token, refreshes it when needed                 ▲   Google + email/password,
   ▼                                                                                   │   verification email,
 app/  Ktor API ── validates tokens against Keycloak's JWKS ──────────────────────────┘   password policy
   │   composes the feature modules
   ├── features/user-onboarding   accounts, eligibility, profile, seller enablement
   ├── features/product-catalog   listings (M3)
   ├── features/bidding           bids (M4)
   ├── features/settlement        orders, payment, fulfilment (M5)
   └── kernel/                    shared: events and outbox, audit, API errors, token validation
   ▼
 PostgreSQL  (one database; each feature owns its tables and migrations)
```

## Modules

| Module | Owns | Read first |
|---|---|---|
| `kernel/` | Event publishing (transactional outbox), audit, the `ApiError` model, Keycloak token validation, test fixtures | [AGENT.md](https://github.com/ruufimon/auction-kotlin/blob/main/AGENT.md) Rule 5 |
| `app/` | Wiring only: configuration, Ktor plugins, mounting each feature's routes, Flyway | `app/src/main/kotlin` |
| `features/<name>/` | One business capability: domain, persistence, service, web routes, migrations, acceptance specs | That feature's `DomainEvents.md` |
| `web/` | The Next.js app and its server-side session layer | [web/README.md](https://github.com/ruufimon/auction-kotlin/blob/main/web/README.md) |
| `deploy/` | Keycloak realm and theme, SigNoz | The README in each folder |

## Rules that shape every change

The rules are in [AGENT.md](https://github.com/ruufimon/auction-kotlin/blob/main/AGENT.md), and CI enforces several of them. The short version:

- **Features don't import each other.** They communicate through versioned domain events in the outbox.
- **One writer per value.** Each table belongs to one feature; nobody else writes it.
- **New product work is a new folder under `features/`,** not edits spread across modules.
- **Shared code goes in `kernel/`,** and adding there is an architecture change that gets reviewed as one.

## Identity

Keycloak handles registration, passwords, email verification, Google sign-in and token issuing. The API never sees a password. On the first `GET /api/v1/me` with a valid token, the API creates the user's Gavel account; after that, account state lives in Gavel:

`PENDING_VERIFICATION → PENDING_CREDIT_ELIGIBILITY → ACTIVE → SUSPENDED`

The decision record is in [requirement.md](https://github.com/ruufimon/auction-kotlin/blob/main/requirement.md) (Keycloak section, PR #60).

## Web app security model

The browser never holds tokens. The Next.js server keeps them in encrypted, httpOnly cookies, and the browser calls the app's own `/api/v1/*`, which forwards to the API with the token attached and refreshes it when it's about to expire. Details: [web/README.md](https://github.com/ruufimon/auction-kotlin/blob/main/web/README.md).

## Observability

The API exports OpenTelemetry metrics to a self-hosted SigNoz. See [deploy/signoz/README.md](https://github.com/ruufimon/auction-kotlin/blob/main/deploy/signoz/README.md) and the service targets in [docs/M2_ONBOARDING_SLO.md](https://github.com/ruufimon/auction-kotlin/blob/main/docs/M2_ONBOARDING_SLO.md).
