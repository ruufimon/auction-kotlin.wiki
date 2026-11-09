# Testing

We work test-first. For product behaviour that means **acceptance-test driven development (ATDD)**: the Gherkin scenarios are the specification, and you make them pass from the outside in.

## The test layers

| Layer | Where | Run with |
|---|---|---|
| Domain and unit tests (Kotlin) | `features/*/src/test/kotlin/**`, `kernel/src/test` | `./gradlew test` |
| Acceptance scenarios (Cucumber, HTTP API, real PostgreSQL via Testcontainers) | `features/<feature>/src/test/resources/acceptance/*.feature` | see below |
| Web unit tests (Vitest) | `web/src/**/*.test.ts` | `cd web && npm test` |
| Browser end-to-end (Playwright, real Keycloak + API + web) | `web/e2e/` | `cd web && npx playwright test` |

## The ATDD loop

1. Find the scenario for your item, or write it with the team. Scenarios use the requirement IDs as tags (for example `@USR-013`).
2. Remove its `@wip` tag and run it. It must fail, for the right reason.
3. Write unit tests and code for the domain, repository and route until it passes.
4. Commit.

Run one scenario by name:

```bash
./gradlew :features:user-onboarding:test --tests '*AcceptanceSuite*' \
    -Dcucumber.filter.name="Reading your own profile" -Dcucumber.plugin=pretty
```

Use `-Dcucumber.filter.name`: a `--tests` filter alone still runs the whole Cucumber suite.

Step definitions drive the HTTP API only. They never reach into the domain to set up state, so a passing scenario proves the behaviour a client sees.

### Excluded tags

`./gradlew test` skips scenarios tagged:

- `@provider`: needs a real Keycloak realm.
- `@cross-feature`: needs another milestone's endpoints.
- `@ui`: covered by the Playwright suite instead. [docs/M2_ONBOARDING_ACCEPTANCE.md](https://github.com/ruufimon/auction-kotlin/blob/main/docs/M2_ONBOARDING_ACCEPTANCE.md) maps each `@ui` scenario to its Playwright test.
- `@wip`: not implemented yet.

## Browser tests

They need the whole local stack ([[First-Day Setup|First-Day-Setup]], steps 3 and 4) with the web app on port 8787, the default `WEB_URL`. They register real users in Keycloak, read verification emails from Mailpit and call the operator endpoints with `X-Internal-Token: dev-operator-token`, so start the API with:

```bash
INTERNAL_API_TOKEN=dev-operator-token ./gradlew :app:run
```

Phone-layout tests are tagged `@phone` and run in a Pixel 7 profile.
