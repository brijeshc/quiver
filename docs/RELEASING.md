# Releasing Quiver

Quiver is distributed straight from this GitHub repository.
There is no package registry and no publish step: a release is a commit on `main` that bumps the version.

## How users get updates

| Install method | Where it reads from | How it picks up a release |
|---|---|---|
| Plugin marketplace | `.claude-plugin/` in this repo | `/plugin marketplace update quiver`, when the `version` in `plugin.json` has changed |
| CLI (`npx github:brijeshc/quiver`) | `main` of this repo | Every run fetches the current `main` |
| Manual copy | A local clone | `git pull` and copy again |

Claude Code uses the `version` field in [`.claude-plugin/plugin.json`](../.claude-plugin/plugin.json) to decide whether an installed plugin is out of date.
**If you push changes without bumping it, existing plugin users may not get them.**

## Cutting a release

1. Bump `version` in both files, to the same value:

   - [`.claude-plugin/plugin.json`](../.claude-plugin/plugin.json) - what the plugin marketplace reads.
   - [`package.json`](../package.json) - what the CLI reports.

   Use semantic versioning: patch for fixes, minor for new skills or features, major for breaking changes such as renamed or removed skills.

2. Commit, tag, and push:

   ```bash
   git commit -am "Release 2.2.0"
   git tag v2.2.0
   git push --follow-tags
   ```

That's the whole release.
The tag is optional, but it gives people a fixed version to install, for example `npx github:brijeshc/quiver#v2.2.0 install`.

## Why not npm?

Quiver used to publish to npm as `@brijeshc2049/quiver`.
That package is deprecated, and `2.0.0` is its last version.
The plugin marketplace and `npx github:` cover everything the npm package did, with nothing to publish and no registry credentials to manage.

`package.json` is marked `"private": true` so it can't be published by accident.
It is still needed: `npx github:brijeshc/quiver` reads it to find the `quiver` command.
