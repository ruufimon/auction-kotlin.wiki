# Welcome to Gavel

Gavel is an online auction marketplace: one account to bid and sell. The backend is Kotlin and Ktor, identity is Keycloak, the web app is Next.js, and everything runs on PostgreSQL.

This wiki is for engineers joining the team. It tells you what to read, what to install, how work flows from the board to production, and where things usually go wrong. It links to the repository instead of repeating it: when the wiki and the repo disagree, the repo wins, and please fix the wiki.

> **Note (2026-11-09):** the local Keycloak setup and the web app are in PRs [#64](https://github.com/ruufimon/auction-kotlin/pull/64) and [#65](https://github.com/ruufimon/auction-kotlin/pull/65). Until they merge, `deploy/keycloak/README.md`, `web/README.md` and `scripts/local-onboarding-smoke.sh` exist only on those branches, so their links here return 404.

## Your first week

1. **Day 1: get it running.** Follow [[First-Day Setup|First-Day-Setup]] until you can register a user in the browser and see the verification email.
2. **Day 1: request access.** Use the checklist in [[Access and Environments|Access-and-Environments]].
3. **Day 2: understand the shape.** Read [[Architecture]], then [AGENT.md](https://github.com/ruufimon/auction-kotlin/blob/main/AGENT.md). AGENT.md holds the rules that CI enforces.
4. **Day 2: understand the product.** Skim [requirement.md](https://github.com/ruufimon/auction-kotlin/blob/main/requirement.md) and [MILESTONES.md](https://github.com/ruufimon/auction-kotlin/blob/main/MILESTONES.md). You don't need every detail; know where to look.
5. **Day 3: learn the loop.** Read [[Development Workflow|Development-Workflow]] and [[Testing]], then pick a small item from the board with your onboarding buddy.
6. **Keep nearby:** [[Troubleshooting]].

## Where things are

| Need | Go to |
|---|---|
| Code | [github.com/ruufimon/auction-kotlin](https://github.com/ruufimon/auction-kotlin) |
| Work items and board | FLO, product **AFA**: [flo.odt.co.th/products/102](https://flo.odt.co.th/products/102/about) |
| Product requirements | [requirement.md](https://github.com/ruufimon/auction-kotlin/blob/main/requirement.md) |
| Milestone plan (M1 to M7) | [MILESTONES.md](https://github.com/ruufimon/auction-kotlin/blob/main/MILESTONES.md) |
| Architecture rules | [AGENT.md](https://github.com/ruufimon/auction-kotlin/blob/main/AGENT.md) |
| Domain events | [DOMAIN_EVENTS.md](https://github.com/ruufimon/auction-kotlin/blob/main/DOMAIN_EVENTS.md) and `features/*/DomainEvents.md` |
| Acceptance specs | `features/<feature>/src/test/resources/acceptance/*.feature` |
