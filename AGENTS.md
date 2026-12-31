# AGENTS.md

Guidance for AI coding agents working in this repository. See
[CONTRIBUTING.md](./CONTRIBUTING.md) for the development setup and checks.

## Dependency updates

Renovate opens the update PRs. When you add or replace a dependency, decide
whether its updates are grouped, and change `packageRules` in
[.github/renovate.json5](./.github/renovate.json5) in the same PR if needed.

- **Tools in `mise.toml`**: minor and patch updates go into the `mise tools`
  group by default, because separate PRs change adjacent lines and conflict.
  Exclude a tool (`"!<name>"` in `matchDepNames`) if it can change what is
  built or how it runs, as `node` does.
- **Plugins in `.dprint.jsonc`**: minor and patch updates go into the
  `dprint plugins` group for the same reason.
- **Renovate itself**: the npm package and the pre-commit hook go into the
  `renovate` group, which is updated once a week, from Sunday noon to Monday
  9:00 (JST), because Renovate is released almost daily.
- **Versions that must match across files**: give them their own group, placed
  after the general rules so that it takes precedence.
- **Everything else**, including major updates: leave it ungrouped, so that one
  problematic update does not hold back the others.
