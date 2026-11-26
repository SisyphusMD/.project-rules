# Contributing

This repo follows the SisyphusMD project rules:
https://forgejo.bryantserver.com/SisyphusMD/project-rules/src/branch/main/RULES.md

Read them first. Issues and pull requests are opened on Forgejo. A change here changes the CI of
every repository under this owner, so it is a pull request that closes an issue, like any other.

This file adds only what is specific to this repo and never loosens the rules. Note rule 9:
no AI attribution, such as a `Co-Authored-By` trailer for an assistant, anywhere in a contribution.

## Tests

- **Run them**: `python3 -I .forgejo/scripts/manifest.py check env.json` from a project-rules
  checkout, and `manifest.py drift` against the other owners' manifests on this git host for a
  value they share.
- **What counts as a test here**: that check passing on the pull request's `env.json`. After a
  merge, the next CI run of any repository under this owner logs `owner manifest: <commit>`.
- **Safety-critical code** (100% coverage): `env.json`, all of it: every value runs inside trusted
  jobs.

## Required checks

The standard set from the rules, once this repo carries the callers.

## Preview branch

None.

## Break-glass

A broken `env.json` on `main` fails the CI of every repository under this owner, this one
included. The maintainer reverts it with a pull request here, removing the failing checks from
this repo's required list for that one merge (rule 20) and putting them back.
