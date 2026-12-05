# Project Operating Instructions (`AGENTS.md`)
> Inherits universal operating rules, tool routing, security boundaries, and delivery workflow from global `AGENTS.md`. Do not duplicate those rules here.

## 1. Run & Recover
- **Health & Diagnostics:** `.\doctor.bat` (or `.\doctor.bat --json`, `.\doctor.bat --smoke`)
- **Full Runbook & CLI Guide:** `docs/RUNBOOK.md`
- **Editor tests:** `node --test mermaid-visual-editor/lib/fileio.test.ts mermaid-visual-editor/lib/serializer.test.ts mermaid-visual-editor/lib/store.test.ts`
- **Host tests:** `cd drawio-desktop && npm test` (12 Node built-in test files in `drawio-desktop/src/test/`).
- **Bundle & sync editor:** `node scripts/sync-visual-editor.cjs`
- **Smoke check:** `python scripts/validate-repo.py`.
- **Doc Impact Check:** `python "%USERPROFILE%\.agent-templates\skills\repo-sync\scripts\doc_graph.py" impact --git-diff .`

## 2. Repository Identity & Stack
- **Project Name:** Mermaid Manager *(shipped product title: **MermaidApp Studio**)*
- **Verification Mode:** `GitHub-First (Remote Configured)` — `origin` -> `https://github.com/Mostakim2005/mermaid-manager.git`, default branch `master`. Upstream tracking remotes `upstream-drawio`, `upstream-drawio-core`, `upstream-editor` are fetch-only (`--no-tags`).
- **Runtime / Stack:** Node.js `>=22.12.0` (`drawio-desktop/package.json` `engines`; dev box runs v24), Electron ^44.9 + vendored draw.io Desktop core (mxGraph) + Next.js 16.1.6 static export (`@xyflow/react` ^12, Zustand ^5, mermaid ^11.12). `npm` in `drawio-desktop/`, `pnpm` in `mermaid-visual-editor/`.
- **Target OS / Build Output:** Windows x64 — `MermaidApp-draw.io-v<version>-Portable.exe` and `MermaidApp-draw.io-v<version>-Setup.exe` (NSIS, per-user, no admin).
- **Shared Libraries & Local Ports:** No `%LOCALAPPDATA%\SharedLibraries` assets; binds no local port. Sibling integrations (opt-in): `RAG Manager :27130`, `Obsidian Agent Manager :27125`, `DeepTutor :8001`, `AnkiConnect :8765`, `CLIProxyAPI :8317`, `Ollama :11434`.
- **Integrates With:** `GaussBoard`, `RAG Manager` (`:27130`), `Obsidian Agent Manager` (`:27125`), `DeepTutor` (`:8001`), `AnkiConnect` (`:8765`), `cli-anything-drawio`, `@contract :: pentagram-interop` (`@pc-manager/contracts/pentagram-interop.md`, `@pc-manager/initiatives/pentagram-rag-completion.md`)

## 3. Verification & Build Commands
- **Format & Lint (`mermaid-visual-editor`):** `cd mermaid-visual-editor && npx eslint .`
- **Static Type Check (`mermaid-visual-editor`):** `cd mermaid-visual-editor && npx tsc --noEmit` *(requires `pnpm install` first)*
- **Unit Tests (host):** `cd drawio-desktop && npm test`
- **Unit Tests (editor):** `node --test mermaid-visual-editor/lib/fileio.test.ts mermaid-visual-editor/lib/serializer.test.ts mermaid-visual-editor/lib/store.test.ts`
- **Integration / E2E (CDP):** `node scripts/verify-ipc-integration.mjs drawio-desktop`
- **Packaged Exe Regression:** `node scripts/verify-packaged-exe.mjs <releases path>`
- **Build & Package (local):** `cd drawio-desktop; node ./sync.cjs; $env:DRAWIO_UNSIGNED='true'; npx electron-builder --config electron-builder-win.json --publish never`
- **Structure & Doc Parity:** `python scripts/validate-repo.py`.

## 4. Repository Layout
- `.github/workflows/` — `ci.yml` (push/PR lint, doc parity, failure reporting) and `build.yml` (`build-portable` Windows release pipeline).
- `drawio-desktop/` — Electron host (`src/main/electron.js`, `src/main/mermaid-ipc.js`, IPC + blessed-path security) and vendored draw.io webapp (`drawio/`). Custom plugin: `drawio/src/main/webapp/plugins/mermaid-visual-editor.js`.
- `mermaid-visual-editor/` — Next.js + React Flow editor source; built into `out/` then bundled into the webapp.
- `scripts/` — `doctor.py`, `sync-visual-editor.cjs`, `check-upstream.cjs`, `verify-ipc-integration.mjs`, `verify-packaged-exe.mjs`, `validate-repo.py`, `report-ci-failure.py`.
- `docs/` — Plain Markdown documentation (`PRODUCT.md`, `ARCHITECTURE.md`, `DECISIONS_AND_TRAPS.md`, `RUNBOOK.md`, `modules/implementation-plan.md`, `modules/release-pipeline.md`, `modules/upstream-tracking.md`).
- `preview/` — On-demand HTML visual previews (`preview/VISUAL_GUIDE.html`; HTML never lives inside `docs/`).

## 5. Critical Trap Warnings
*(Full rationale and code anchors live in `docs/DECISIONS_AND_TRAPS.md`.)*
- **Config JSON BOM Breaks Blessed Paths:** Never write `%APPDATA%\draw.io\config.json` with UTF-8 BOM — `electron-store` parses nothing and every folder reports not authorised.
- **Visual Editor Hydration Depends on Absolute Next URLs:** Never hand-copy `out/` or rewrite `/_next/` to relative paths — deploy only via `scripts/sync-visual-editor.cjs`.
- **Electron Removes Prompt and Confirm:** Never call `window.prompt()`/`confirm()`/`alert()` in the renderer — use `inAppDialog`/`appPrompt`/`appConfirm`.
- **Plugin Idempotency Guard Is Window-Global:** Never move `window.__mermaidStudioPluginInitialized` back into closure scope.
- **CSP and Base-URI Interactions With Iframe:** Never loosen draw.io's CSP or add `<base>` tags — route fixes through `/_next/` redirect.
- **Portability of Verification Scripts:** Never spawn Electron from a verifier without deleting `ELECTRON_RUN_AS_NODE` from the child env.
- **Mmd Open Renames To Unsaved Drawio:** `readGraphFile` renames opened `.mmd` tabs to `<stem>.drawio`; never assume `Ctrl+S` writes back to `.mmd`.
- **Atomic Temp Rename For Mermaid Writes:** Never overwrite `.mmd`/`.md` in place with `O_TRUNC` — stage `.tmp`, `sync()`, then `rename()`.

<!-- gitnexus:start -->
# GitNexus — Code Intelligence

This project is indexed by GitNexus as **mermaid-manager** (16091 symbols, 48920 relationships, 532 execution flows).

> Index stale? Run `node .gitnexus/run.cjs analyze --index-only` from the project root — it auto-selects an available runner. No `.gitnexus/run.cjs` yet? Bootstrap with `npx`, `bunx`, or `pnpm dlx` — e.g. `bunx gitnexus@latest analyze` (npm 11 npx crash; #1939).

## Always Do

- **MUST run impact before editing.** Use `impact({target: "symbolName", direction: "upstream"})` or `node .gitnexus/run.cjs impact "symbolName" --direction upstream --repo .`; report callers, processes, and risk. Never substitute grep for graph analysis.
- **MUST analyze graph changes before committing.** Use `detect_changes({scope: "all"})` (MCP) or `node .gitnexus/run.cjs detect-changes --scope all --repo .` (CLI fallback). `partial: true` or `truncated: true` is not a clean check — a zero means unseen, not unaffected; re-run it. For regression review: `detect_changes({scope: "compare", base_ref: "master"})` or `node .gitnexus/run.cjs detect-changes --scope compare --base-ref "master" --repo .`.
- MUST warn on HIGH/CRITICAL `risk` pre-edit; never use `riskSharedAxes` to waive a HIGH/CRITICAL `risk` warning. Compare File/symbol: MCP File omits axes; Graph-RAG expands File.
- **MUST treat `risk: UNKNOWN` as unresolved, not as low.** An empty caller set is not evidence the symbol is unused — it can also mean the callers are not resolvable by the index (plain-object property access, dynamic dispatch, cross-language calls). `impact` pairs `UNKNOWN` with a `riskNote` saying so. Confirm with a text search before treating the symbol as safe to change or delete; do not proceed on the strength of a zero.
- **MUST use `query({search_query: "concept"})` for concepts/flows, `context({name: "symbolName"})` for a named symbol, or `impact` for blast radius, on read-only callers, dependencies, imports, or execution flow.** Graph first; text search only for empty/`UNKNOWN`/literals.
- For security review, `explain({target: "fileOrSymbol"})` lists taint findings (source→sink flows; needs `analyze --pdg`).

## Never Do

- NEVER edit a function, class, or method before MCP/CLI impact analysis.
- NEVER ignore HIGH or CRITICAL risk warnings from impact analysis, and never read `UNKNOWN` as an all-clear — it means the walk could not answer, which is the one verdict that requires confirming by other means.
- NEVER rename symbols with find-and-replace — use `rename` which understands the call graph.
- NEVER commit before MCP/CLI graph change analysis.

## Resources

| Resource | Use for |
| --- | --- |
| `gitnexus://repo/mermaid-manager/context` | Codebase overview, check index freshness |
| `gitnexus://repo/mermaid-manager/clusters` | All functional areas |
| `gitnexus://repo/mermaid-manager/processes` | All execution flows |
| `gitnexus://repo/mermaid-manager/process/{name}` | Step-by-step execution trace |

## CLI

| Task | Read this skill file |
| --- | --- |
| Understand architecture / "How does X work?" | `.claude/skills/gitnexus-exploring/SKILL.md` |
| Blast radius / "What breaks if I change X?" | `.claude/skills/gitnexus-impact-analysis/SKILL.md` |
| Trace bugs / "Why is X failing?" | `.claude/skills/gitnexus-debugging/SKILL.md` |
| Rename / extract / split / refactor | `.claude/skills/gitnexus-refactoring/SKILL.md` |
| Tools, resources, schema reference | `.claude/skills/gitnexus-guide/SKILL.md` |
| Index, status, clean, wiki CLI commands | `.claude/skills/gitnexus-cli/SKILL.md` |

<!-- gitnexus:end -->
