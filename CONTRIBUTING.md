# Contributing to Schyr

**Schyr** is pronounced *sheer* (/ʃɪər/), rhymes with *clear*. Like sheer fabric, you can see straight through it.

Thanks for helping. These rules apply across the Schyr organization.

## Developer Certificate of Origin (DCO)

Every commit must include a `Signed-off-by` line:

```
Signed-off-by: Your Name <you@example.com>
```

Use `git commit -s` so Git adds it for you. The DCO check on pull requests fails without it.

## Branch naming

Prefer prefixes: `feature/`, `fix/`, `chore/`, `docs/`, `ci/`, `refactor/`.

## Pull requests

- Open against `main`.
- Keep changes focused.
- Fill in the PR template.
- CI (`ci`, `dco`) must pass.
- One approval is required (org admins may bypass until there is a second maintainer).

## RFCs

Language and IR changes go through the [`rfcs`](https://github.com/Schyr/rfcs) repository. Open a discussion in the **RFC discussion** category first when you want early feedback.

## Proposing a new project name

Schyr is the current name. To propose a completely new one:

1. Open a discussion in the **Naming** category on the main repo (use the Name proposal form).
2. Include pronunciation, meaning, and proof that the bare GitHub org, crates.io, PyPI, and npm names are free.
3. Maintainers shortlist gate-passing proposals (at most 7) and may poll them against **Keep Schyr**.
4. If a new name wins, the project renames **once**, before the first public release.

See [GOVERNANCE.md](GOVERNANCE.md) for the full process.

## Code of conduct

[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Contact: gerreich.dev@gmail.com.
