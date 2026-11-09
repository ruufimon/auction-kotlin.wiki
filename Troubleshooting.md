# Troubleshooting

Things that have actually bitten the team. Add yours.

## Local stack

**I changed `deploy/keycloak/gavel-realm.dev.json` and Keycloak ignores it.**
Keycloak imports the realm only when it doesn't exist yet. Recreate the container (local data is not kept):

```bash
docker compose -f docker-compose.dev.yml up -d --force-recreate keycloak
```

**Port 3000 is already in use.** Serve the web app on 8787 instead; see [[First-Day Setup|First-Day-Setup]], step 4. Keycloak accepts redirects to both.

**Sign-in says "Account is not fully set up".** The user hasn't verified their email. Click the link in Mailpit (http://localhost:8025), or use the verified seeded user.

**The API won't start: it can't reach PostgreSQL or Keycloak.** Check `docker compose -f docker-compose.dev.yml ps`: all three services should be healthy. Keycloak can take a minute on first start.

**Stopping background processes killed my terminal.** `pkill -f <pattern>` also matches the shell running the command if the pattern appears in it. Use `pgrep -f '[A]pplicationKt'` (the brackets stop it matching itself), then `kill` the PID.

## Tests and build

**My new migration broke `MigrationTest`.** It asserts how many migrations exist. Bump the expected count in `app/src/test/.../MigrationTest.kt`.

**Running one Cucumber scenario runs all of them.** Use `-Dcucumber.filter.name="..."`; see [[Testing]].

**CI's Docker job failed downloading Gradle (HTTP 5xx from services.gradle.org).** That's an outage, not your change. Re-run the failed job: `gh run rerun <run-id> --failed`.

**Playwright says the browser is missing.** Run `npx playwright install chromium` in `web/`.

## Web app

**The browser can't see the access token.** That's deliberate: tokens stay on the Next.js server in encrypted cookies. Call `/api/v1/...` on the web app's own origin and the server attaches the token.

**After signing in I'm bounced to a different page.** Pages are guarded by account state: unverified accounts go to verify-email, accounts that haven't passed eligibility go to the eligibility check, and `/sell` is for sellers only. The rules are in `web/src/lib/routes.ts`.
