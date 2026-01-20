# Syncpack Pre-release Version Bug Reproduction

This repo demonstrates a bug in syncpack where semver groups with `range: ""` don't flag pre-release versions with carets.

## Setup

```
packages/
├── pkg-a/package.json  # exact version: 7.0.0-dev.20260117.1
└── pkg-b/package.json  # caret version: ^7.0.0-dev.20260117.1
```

Both packages have:
- `@typescript/native-preview` - pre-release version
- `lodash` - stable version (for comparison)

## The Bug

Run `npx syncpack lint`:

```
= Default Version Group ========================================================
✘ @typescript/native-preview 7.0.0-dev.20260117.1 → ^7.0.0-dev.20260117.1 [HighestSemverMismatch]
✘ lodash ^4.17.21 → 4.17.21 [SemverRangeMismatch]

= pin all ranges ===============================================================
✘ lodash ^4.17.21 → 4.17.21 [SemverRangeMismatch]
✓ 3 valid   <-- @typescript/native-preview NOT flagged!
```

### Expected Behavior

Both `lodash` and `@typescript/native-preview` should show:
- `^X.Y.Z → X.Y.Z` with `SemverRangeMismatch` (remove caret)

### Actual Behavior

**lodash (stable version)**: CORRECT
- `^4.17.21 → 4.17.21` with `SemverRangeMismatch`

**@typescript/native-preview (pre-release)**: WRONG
- Version group suggests `7.0.0-dev.20260117.1 → ^7.0.0-dev.20260117.1` (ADD caret!)
- Semver group `pin all ranges` shows `✓ valid` instead of flagging the caret

## Root Cause

Syncpack's semver group with `range: ""` doesn't apply to pre-release versions. Additionally, the "Highest Semver" comparison considers `^7.0.0-dev.x` as "higher" than `7.0.0-dev.x` for pre-release versions.
