# actions-gh-release

Fork of [softprops/action-gh-release](https://github.com/softprops/action-gh-release). The published major is `@v1`. Upstream's current major is `v3`. Do not retag this fork to match upstream.

Port behavioral fixes onto this tree. Do not merge upstream git history. Upstream commits `dist/index.js`, uses npm, and publishes `v3`. This repo builds `dist/index.cjs` in the GitHub `release` workflow and runs checks on Forgejo with `build-node26`. Do not commit `dist/` on `main`.

`action.yml` runs on the Node 24 Actions runtime. CI and `package.json` use Node 26. Leave that split alone.

Keep release lookup, updates, upload races, and finalization in `src/github.ts`. Keep parsing and path globs in `src/util.ts`. `src/index.ts` only wires inputs to those two.

Do not put a `permissions` block in `.forgejo` workflows. Forgejo ignores it and warns on every run.
