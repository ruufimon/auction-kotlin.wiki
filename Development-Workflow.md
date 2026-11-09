# Development Workflow

## From item to production

1. **Pick an item** on the FLO board (product **AFA**). Read the product's and board's agent instructions too: humans and AI agents follow the same rules here.
2. **Move it to In progress** when you start.
3. **Branch** from `main` (see naming below).
4. **Write the failing test first** (see [[Testing]]), then the code.
5. **Commit** with Conventional Commits and a `Refs:` footer.
6. **Open a PR** against `main`. CI must be green.
7. **Merge**, then move the item to **Done**. Merging to `main` deploys the API to DigitalOcean automatically.

## The board

| Column | Meaning |
|---|---|
| To do | Agreed and ready to start |
| In progress | Someone is working on it, or its PR is open |
| Done | Merged to `main` |

Epics AFA-1 to AFA-7 are the milestones M1 to M7.

**Open questions go on the item,** not in chat, so the decision is recorded where the work is. Post each round as a new comment with questions lettered A, B, C, each with a suggestion. Tag the item "Open questions" and link the comment at the top of the description. When an answer settles a question, add it under "Decided" at the top of the description. Remove the tag when everything is answered.

GitHub issues #19 to #54 were copied to FLO on 2026-11-09 and each links to its FLO item. FLO is the board of record now.

## Branches

`<type>/<short-topic>`, using the same types as commits. Examples from the history: `feat/m2-onboarding-bootstrap`, `docs/m3-catalog-plan`, `fix/...`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): subject`, about 72 characters at most, details in the body, and a `Refs:` footer naming every FLO item the commit touches.

```
feat(web): seller area with seller-only guard, active nav and root error page

Completes the app shell: route rules in src/lib/routes.ts, the /sell
area for sellers, and a root-layout error page.

Refs: AFA-11
```

The scope is the area of the code: `onboarding`, `kernel`, `app`, `web`, `keycloak`, `ci`, `docker` and so on.

## Pull requests

- One topic per PR. If work depends on an unmerged PR, base it on that branch (a stacked PR) and say so in the description; merge the base first.
- Describe what changed and why, how you tested it, and anything a reviewer should look at closely.
- CI runs on every PR:

| Job | What it checks |
|---|---|
| Test | `./gradlew test`: Kotlin unit and acceptance tests |
| Docker build and smoke test | API image builds and its health endpoints answer |
| Web build, unit tests and image smoke test | Typecheck, Vitest, Next.js build, web image |
| Browser end-to-end | Playwright against real Keycloak, API and web app |

## Database migrations

Each feature owns its migrations under `src/main/resources/db/migration/<feature>/`. Naming, ordering and rules are in [AGENT.md](https://github.com/ruufimon/auction-kotlin/blob/main/AGENT.md) (Database Migrations). Never edit a migration that has been merged; add a new one.
