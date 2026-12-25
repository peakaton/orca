# xterm.js in Orca

Orca's own copy of [xterm.js](https://github.com/xtermjs/xterm.js) (MIT, see `LICENSE`). Edit the TypeScript here; there
are no patch files to regenerate. `upstream.json` records the upstream commit it is based on.

The folders match upstream's, so its diffs line up:

| Folder                                            | Package                                       |
| ------------------------------------------------- | --------------------------------------------- |
| `src/`, `typings/`, `css/`                        | `@xterm/xterm`                                |
| `headless/`                                       | `@xterm/headless`, built from the same `src/` |
| `addons/addon-{webgl,search,serialize,image}`     | the addons Orca changes                       |
| `variants/`, `scripts/`, `tests/`, `*.config.mts` | Orca's build, upstream merge and test setup   |

The fit, ligatures, unicode11 and web-links addons still come from npm. The mobile app has its own npm copy and patch
under `mobile/patches`.

## Changing xterm

1. Edit the source. Mark a changed test or a surprising line with an `// Orca:` comment.
2. `pnpm build:packages` rebuilds what changed. `pnpm dev`, `pnpm test` and the build scripts run it first. Restart
   `pnpm dev` after an edit here.
3. `pnpm --dir src/packages/xterm test` runs xterm's unit tests.

Upstream's code style stays as it is, so Orca's linters and formatter skip `src/`, `addons/` and `typings/`.

## Variants

Two small patches in `variants/` are applied to a temporary copy during the build. `headless-core.patch` and
`addons-core.patch` hold back core edits that `@xterm/headless` and the addons did not have when xterm was still patched
through npm. To ship those edits there too, delete the matching hunks.

If an edit makes a patch fail to apply, the build stops and names it. Fix the patch by hand.

## Bun hooks

The Bun AOT builds compile xterm from TypeScript, through the `orca-source` export condition. Without a JIT, xterm's
per-character calls are slow there, so that copy has its own fast path. It is ordinary TypeScript in `src/common/bun/`,
called from comments in xterm's files that the build turns into code in `headless/source/` only:

```ts
// #bun: this line is added
// #bun-next: this line replaces the one below it
```

Everywhere else they stay comments, so the Node and desktop bundles do not contain the fast path.

- Keep hooks to a few lines and put the logic in `src/common/bun/`.
- The build type-checks `headless/source/`, and `test` runs the core tests a second time with the hooks on.
- An upstream change next to a hook shows up as a merge conflict.
- AOT speed depends on types. Pass typed arrays and integers (`x | 0`) to loops, and use xterm's own types rather than
  look-alike interfaces. Count instructions before and after a change; timings are too noisy to show a few percent.

## Merging upstream

```sh
pnpm --dir src/packages/xterm merge-upstream <full commit hash>
```

It makes a three-way merge of every vendored file, updates `upstream.json` and lists conflicts. Then:

1. Resolve the conflicts.
2. Set each `package.json` version to the npm release built from that commit.
3. Update the four npm addons in the root `package.json` to match.
4. Run `check:upstream-build` and `test` in this folder.

`check:upstream-build` builds the untouched upstream commit with Orca's tools and compares the result with the bundles
xterm published. CI runs it on every change here, so a compiler or minifier update cannot change the output unnoticed.
`terser` is pinned in `pnpm-workspace.yaml` for this reason.
