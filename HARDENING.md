<!-- markdownlint-disable -->

# Hardening Report: crazy-max--ghaction-github-runtime/v4.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **crazy-max--ghaction-github-runtime/v4.0.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

All `uses:` references in .github/workflows/ci.yml use mutable version tags instead of pinned full SHA digests, making the workflow vulnerable to supply-chain attacks if the referenced action tags are moved or compromised. Unpinned references: `actions/checkout@v6` (3 occurrences), `actions/setup-go@v6` (1 occurrence).

Locations:

- `.github/workflows/ci.yml:24`
- `.github/workflows/ci.yml:43`
- `.github/workflows/ci.yml:52`
- `.github/workflows/ci.yml:57`

### unpinned-uses (severity: high)

All `uses:` references in .github/workflows/labels.yml use mutable version tags instead of pinned full SHA digests. Unpinned references: `actions/checkout@v6`, `crazy-max/ghaction-github-labeler@v5`.

Locations:

- `.github/workflows/labels.yml:27`
- `.github/workflows/labels.yml:30`

### unpinned-uses (severity: high)

All `uses:` references in .github/workflows/validate.yml use mutable version tags instead of pinned full SHA digests. Unpinned references: `actions/checkout@v6`, `docker/bake-action/subaction/list-targets@v6`, `docker/bake-action@v6`.

Locations:

- `.github/workflows/validate.yml:20`
- `.github/workflows/validate.yml:23`
- `.github/workflows/validate.yml:40`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned all mutable `uses:` references to full commit SHAs across three workflow files:
- `.github/workflows/ci.yml`: `actions/checkout@v6` (3 occurrences) → `@df4cb1c069e1874edd31b4311f1884172cec0e10 # v6`; `actions/setup-go@v6` → `@924ae3a1cded613372ab5595356fb5720e22ba16 # v6`
- `.github/workflows/labels.yml`: `actions/checkout@v6` → `@df4cb1c069e1874edd31b4311f1884172cec0e10 # v6`; `crazy-max/ghaction-github-labeler@v5` → `@24d110aa46a59976b8a7f35518cb7f14f434c916 # v5`
- `.github/workflows/validate.yml`: `actions/checkout@v6` → `@df4cb1c069e1874edd31b4311f1884172cec0e10 # v6`; `docker/bake-action/subaction/list-targets@v6` and `docker/bake-action@v6` → `@5be5f02ff8819ecd3092ea6b2e6261c31774f2b4 # v6`
All SHAs were resolved via lookup_action_sha. Original tag names preserved as inline comments.

