# First-Day Setup

Goal for today: the full stack running on your machine, and a user you registered yourself reaching the profile page.

## 1. Install

| Tool | Version | Why |
|---|---|---|
| Git | any recent | |
| JDK | **21** (Temurin recommended) | Backend; Gradle toolchains expect 21 |
| Docker with Compose v2 | recent | PostgreSQL, Keycloak, Mailpit, Testcontainers |
| Node.js | **22.13 or newer** | Web app |
| GitHub CLI (`gh`) | optional | PRs and CI from the terminal |

You don't need to install Gradle; use `./gradlew`.

## 2. Clone and build

```bash
git clone git@github.com:ruufimon/auction-kotlin.git
cd auction-kotlin
./gradlew build
```

The build compiles every module, runs the unit and acceptance tests (Testcontainers starts its own PostgreSQL, so Docker must be running) and checks module boundaries. The first run downloads Gradle and dependencies and takes a few minutes.

## 3. Start the local stack

```bash
docker compose -f docker-compose.dev.yml up -d postgres keycloak mailpit
./gradlew :app:run
```

| Service | URL | Login |
|---|---|---|
| API | http://localhost:8080/health/ready | |
| Keycloak admin | http://localhost:8180/admin | `admin` / `admin` (local only) |
| Mailpit (email inbox) | http://localhost:8025 | |

Seeded users and token commands are in [deploy/keycloak/README.md](https://github.com/ruufimon/auction-kotlin/blob/main/deploy/keycloak/README.md): `buyer@gavel.local` / `dev-password-buyer` is verified and ready to use.

## 4. Start the web app

In a second terminal:

```bash
cd web
npm install
npm run dev        # http://localhost:3000
```

If port 3000 is taken on your machine, build and serve on 8787 instead (Keycloak accepts both):

```bash
npm run build
APP_ORIGIN=http://localhost:8787 GAVEL_ALLOW_DEV_DEFAULTS=true npm start
```

## 5. Check it works

1. Open the web app and choose **Create account**.
2. Register with any email and a password of at least 12 characters.
3. Open Mailpit, click the verification link.
4. Complete the eligibility check (for example age 35, income 60,000, wealth 30,000).
5. You land on your profile with the account **ACTIVE**.

Optional API-only check: `scripts/local-onboarding-smoke.sh`.

## 6. Run the browser tests once

With the stack and the web app running on 8787:

```bash
cd web
npx playwright install chromium   # first time only
npx playwright test
```

All tests should pass. If something fails, see [[Troubleshooting]] before asking; then ask.
