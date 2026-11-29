# Governance

**Schyr** is pronounced *sheer* (/ʃɪər/), rhymes with *clear*. Like sheer fabric, you can see straight through it.

## Maintainers

- **Core team** (`@Schyr/core`): overall direction, releases, naming decisions.
- **Area owners:**
  - `@Schyr/compiler` — parser, checker, IR
  - `@Schyr/targets` — Target SDK, code generators, conformance
  - `@Schyr/tooling` — CLI and package manager
  - `@Schyr/docs` — documentation and community files

CODEOWNERS in each repository maps folders to these teams.

## RFC process

Substantial language or IR changes require an RFC in the [`rfcs`](https://github.com/Schyr/rfcs) repository. Use the template there. Discussion happens in the **RFC discussion** category before or alongside the pull request.

## Naming process

1. **Propose** — open a Naming discussion (or a Name Proposals row in Notion) with the name, pronunciation, meaning, and availability checks.
2. **Hard gate** — bare GitHub org, crates.io, PyPI, and npm must all be free. No `-lang` suffix. Failures are rejected with the reason.
3. **Soft checks** — `.dev` domain, same-name repos, trademarks, ease of saying aloud.
4. **Shortlist** — maintainers move at most 7 gate-passing proposals to a shortlist.
5. **Vote** — a GitHub Discussions poll may run those shortlisted names against **Keep Schyr**.
6. **Rename once** — if a new name wins, rename the org, repos, packages, and docs once before the first public release. Immediately recreate an empty `schyr` organization so the old name cannot be claimed by someone else.

If no proposal wins, the name stays Schyr.

## Decision log

Project decisions are recorded in the Notion Decisions page until a public docs site exists.
