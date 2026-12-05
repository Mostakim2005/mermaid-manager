# Upstream Tracking & Selective Merge (`upstream-tracking.md`)
> Deep-dive companion to `Upstream Tracking And Selective Merge` — the exact remotes, why they are `--no-tags`, and the recipes for inspecting and merging upstream work without polluting release versioning.

## 1. Why Three Remotes
`Mermaid Manager` vendors three upstream projects as ordinary source directories. Each keeps its own fetch-only remote so drift can be measured without making the working tree a submodule checkout.

| Remote Name | Upstream Repository | Local Target Directory |
| --- | --- | --- |
| `upstream-drawio` | `https://github.com/jgraph/drawio-desktop.git` | `drawio-desktop/` |
| `upstream-drawio-core` | `https://github.com/jgraph/drawio.git` | `drawio-desktop/drawio/` |
| `upstream-editor` | `https://github.com/saketkattu/mermaid-visual-editor.git` | `mermaid-visual-editor/` |

## 2. Why `--no-tags` Is Mandatory
Release versioning derives the next version from the newest local `v*` tag. Upstream publishes hundreds of its own tags. If a plain `git fetch` pulls them in, the version calculation picks up a foreign tag and the next release number jumps to a meaningless value.

**Rule:** every fetch against these remotes uses `--no-tags`. This is the mechanism behind `Tag Versioning Collision` in the historical notes; the enforced form is `Release Tag Is the Version Source of Truth`.

## 3. Health Check
Run the drift reporter: `node scripts/check-upstream.cjs` (`scripts/check-upstream.cjs :: run`). It reads `drawio-desktop/drawio/VERSION`, prints the last five upstream commits for both `upstream-drawio/dev` and `upstream-editor/master`, and reports the version delta.

## 4. Recipes

### Diff a local file against upstream
```bash
git diff upstream-drawio/dev:src/main/electron.js drawio-desktop/src/main/electron.js
```

### Apply one upstream commit into a subdirectory
```bash
git diff <COMMIT_HASH>^! | git apply --directory=drawio-desktop/
```

### Subtree-merge an entire upstream branch
```bash
git merge -s recursive -X subtree=drawio-desktop/ upstream-drawio/dev
```

## 5. Constraints That Make This Necessary
* Upstream `drawio-desktop` hardcodes external plugin loading off (`drawio-desktop/src/main/electron.js :: isPluginsEnabled`), so the fork cannot be reduced to an external plugin — see `Keep Flattened Drawio Fork Reject External Plugin`.
* Our only custom seam inside the vendored webapp is `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js`, reached from `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js :: mxscript`. Keep upstream boot hooks to a single line each so merges stay trivial.
* Nested commit history for the two vendored repositories is not inside this repo (backed up locally during the flatten); future changes are committed once, at the root — see `One Flattened Repository for Cloud Builds`.
