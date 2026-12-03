# Project agent memory

Home Assistant custom integration for Vorwerk robot vacuums, installed through HACS as a custom repository.

## Versioning and releases

- Every fix PR raises `"version"` in `manifest.json` in the same PR, so each fix reaches HACS users as its own clean version.
- After the fix PR is merged, create a GitHub release tagged with that exact version.
- Documentation-only changes are not fixes: they do not raise the version or get a release.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
