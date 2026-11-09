# Access and Environments

## Access to request on day 1

Ask your onboarding buddy or the team lead. Replace "TBD" with the real owner when you know it.

| System | What for | Who grants it |
|---|---|---|
| GitHub `ruufimon/auction-kotlin` | Code, PRs, CI | TBD |
| FLO, product AFA | Board and work items | TBD |
| DigitalOcean (team account) | App Platform app `gavel`, databases, logs | TBD |
| SigNoz | Metrics and dashboards | TBD |
| Keycloak admin (production) | Realm settings, users. **Not deployed yet** | TBD |

**Secrets** never go in the repository, chat or FLO. Production secrets (`ASSESSMENT_ENCRYPTION_KEY`, `INTERNAL_API_TOKEN`, database credentials, the SigNoz ingest token) live in DigitalOcean App Platform as encrypted environment variables. Where the team keeps its own copy: TBD.

## Environments

| Environment | API | Web app | Keycloak | Database |
|---|---|---|---|---|
| Local | http://localhost:8080 | http://localhost:3000 or :8787 | http://localhost:8180 (realm `gavel`) | Docker `postgres` |
| CI | Started per job | Started per job | Docker, same realm file | Docker / Testcontainers |
| Production | https://gavel-ii74u.ondigitalocean.app | Not deployed yet | Not deployed yet | DigitalOcean managed PostgreSQL `gavel-db` (not created yet) |

**Production status (2026-11-09):** the API deploys from `main` automatically, but production is still on the pre-M1 build until the `gavel-db` database is created and the app spec applied. After that, sign-in can't work until the production Keycloak realm is deployed (FLO AFA-8, GitHub #19). Until then the API rejects every bearer token with 401. The web app's deployment is AFA-28 (#44).

## Local-only credentials

These are for your machine only and are committed on purpose:

- Keycloak admin: `admin` / `admin`
- Seeded users: `buyer@gavel.local` / `dev-password-buyer` (verified), `unverified@gavel.local` / `dev-password-unverified`
- Operator token for `/internal/*`: whatever you set as `INTERNAL_API_TOKEN` (tests use `dev-operator-token`)
