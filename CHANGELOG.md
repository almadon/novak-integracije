# Changelog

What changed in this repository and why. Entry types follow
[conformIT's changelog standard](https://github.com/almadon/conformIT/blob/main/docs/changelog-and-versioning.md).
Add an entry under Unreleased when a change merges.

**Versions.** No releases have been cut and there are no tags. The repository holds no integration yet.

## Unreleased

- **Docs**: The CI file's note on where to copy an image build from now points at the core repository, since novak-konzol is superseded.
- **Docs**: Added this changelog and rebuilt the short history so far. ([#3](https://github.com/almadon/novak-integracije/pull/3))

## 2026-08-16 to 2026-11-24, never released (reconstructed from the commit and pull request record)

Written on 2026-12-05 from the record, not at the time.

- **Added**: The repository was created, and `memory-mcp` moved here, because an adapter is an integration
  rather than part of the core. ([`72770ee`](https://github.com/almadon/novak-integracije/commit/72770ee))
- **Changed**: Conventional commits enforced by a hook, as in the core repository. ([`e049e8e`](https://github.com/almadon/novak-integracije/commit/e049e8e))
- **Changed**: CI moved to GitHub Actions and ghcr.io, since the old workflow could not run on GitHub.
  ([`fff287d`](https://github.com/almadon/novak-integracije/commit/fff287d))
- **Fixed**: Lockfiles added; the reason was not recorded. ([`7a8d38f`](https://github.com/almadon/novak-integracije/commit/7a8d38f))
- **Fixed**: `memory-mcp` failed its typecheck, which stopped CI. ([`5c4d0ce`](https://github.com/almadon/novak-integracije/commit/5c4d0ce))
- **Removed**: `memory-mcp`, because Hindsight speaks MCP itself and scopes each connection to one memory
  bank, so the adapter was no longer needed. ([`6c52258`](https://github.com/almadon/novak-integracije/commit/6c52258))
- **Docs**: Absolute links between repositories, since relative ones were broken on the web; Tududi recorded
  as needing no adapter; a duplicated heading fixed. ([`a041d00`](https://github.com/almadon/novak-integracije/commit/a041d00), [`181a32c`](https://github.com/almadon/novak-integracije/commit/181a32c), [`2db3bd6`](https://github.com/almadon/novak-integracije/commit/2db3bd6))
- **Changed**: Updated `.gitignore`; the reason was not recorded. ([`e436499`](https://github.com/almadon/novak-integracije/commit/e436499))
- **Docs**: Added the MIT licence, since a public repository without one is all rights reserved.
  ([#1](https://github.com/almadon/novak-integracije/pull/1))
- **Docs**: Rewrote the README in the section order shared across projects.
  ([#2](https://github.com/almadon/novak-integracije/pull/2))
