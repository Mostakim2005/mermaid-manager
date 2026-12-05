# Mermaid Manager - Modules 11-14 Audit

## Metadata
| Field | Value |
| :--- | :--- |
| **Repository** | `Mostakim2005/mermaid-manager` (`C:\Users\kazir\Documents\Agentic Harness\Mermaid Manager`) |
| **Branch** | `master` |
| **Commit SHA** | `f1d21fba6d7e371bbed63e0027d1557c87561355` |
| **Audit Scope** | `audits.md` Modules 11–14 + Module 15 Phased Plan (aligned to `ECOSYSTEM_INTEGRATION_CONTRACT.md` v2.0.0) |
| **Companion External CLI Audited** | `cli-anything-drawio` (`C:\Users\kazir\AppData\Local\Python\pythoncore-3.15-64\Lib\site-packages\cli_anything\drawio`) |

## Coverage Ledger
* **Inspected:**
  * `AGENTS.md`, `README.md`, `docs/PRODUCT.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS_AND_TRAPS.md`
  * `.github/workflows/build.yml`, `scripts/check-upstream.cjs`, `scripts/sync-visual-editor.cjs`
  * `drawio-desktop/package.json`, `drawio-desktop/electron-builder-win.json`, `drawio-desktop/src/main/args.js`, `drawio-desktop/src/main/electron-preload.js`, `drawio-desktop/src/main/electron.js` (targeted audit of `blessedPaths`, `/_next/` intercept, CLI export `.mmd`, `rendererReq` IPC handlers, `isPluginsEnabled`)
  * `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js` (`readGraphFile` `.mmd` handling, `mxscript` plugin injection), `PostConfig.js`, `index.html`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js` (full function outline + sections 8, 9, 10a, 11–17)
  * `mermaid-visual-editor/package.json`, `mermaid-visual-editor/app/page.tsx`, `mermaid-visual-editor/bin/cli.js`, `mermaid-visual-editor/lib/fileio.ts`, `mermaid-visual-editor/lib/serializer.ts`, `mermaid-visual-editor/lib/parser.ts`
  * `cli_anything/drawio/utils/drawio_backend.py`, `cli_anything/drawio/core/export.py`
* **Intentionally Skipped:**
  * `node_modules/`, `.next/`, `out/`, vendored upstream `drawio-desktop/drawio/` core files outside the fork's plugin/boot seams.
* **Runtime Validation Pending (`needs_validation`):**
  * Live CDP / packaged `.exe` execution (`scripts/verify-ipc-integration.mjs`, `scripts/verify-packaged-exe.mjs`) was not executed in this read-only audit pass.

---

## Module 11: Architectural Decisions & Structural Robustness

### `[M11-01]` — Keep Flattened `drawio-desktop` Fork (External Plugin Rejected)
* **ID & Module:** `[M11-01]` — Module 11
* **Status:** `confirmed`
* **Severity / Impact:** `High`
* **Exact File Paths & Symbols:**
  * `drawio-desktop/src/main/electron.js :: rendererReq` (`isPluginsEnabled`, `mermaidListFolder`, `mermaidReadFile`, `mermaidWriteFile`, `mermaidDeleteFile`, `onBeforeRequest`)
  * `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js :: App.prototype.readGraphFile`
* **Root Cause / Rationale:** Older `PORT.md` guidance proposed stripping `Mermaid Manager` down to an external `drawio-desktop` plugin. Actual source inspection disproves feasibility: upstream `electron.js` hardcodes `isPluginsEnabled` to `false` (*"External plugins were removed; only built-in plugins remain"*), while core features (`Diagrams & Folders Hub` C:-drive access and offline `/_next/` Turbopack hydration of `mermaid-visual-editor`) require custom Electron main-process IPC and request interception.
* **Concrete Actionable Fix or Patch Spec:** Lock the flattened fork architecture (`scripts/check-upstream.cjs` `--no-tags` tracking); never extract to an external plugin.

### `[M11-02]` — Split 4,227-LOC `mermaid-visual-editor.js` Monolith Without Disturbing Upstream Hooks
* **ID & Module:** `[M11-02]` — Module 11
* **Status:** `confirmed`
* **Severity / Impact:** `Medium`
* **Exact File Paths & Symbols:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: initMermaidStudioPlugin`
* **Root Cause / Rationale:** All custom UI, modals, localStorage workspace, disk IPC, 11-step syntax fixer, radar/infographic SVG generators, Hub, Studio, and toolbar injection live inside a single 4,227-LOC IIFE closure. Meanwhile `ElectronApp.js`, `PostConfig.js`, and `index.html` only contain single-line `<script>`/`mxscript` references to `plugins/mermaid-visual-editor.js`.
* **Concrete Actionable Fix or Patch Spec:** Decompose `mermaid-visual-editor.js` into modular TypeScript/ESM files under `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-studio/` and bundle them into `plugins/mermaid-visual-editor.js` during `scripts/sync-visual-editor.cjs` (preserving `window.__mermaidStudioPluginInitialized` and single-line upstream load hooks).

### `[M11-03]` — Non-Atomic Disk Writes & Wildcard `postMessage` / Double-Load Race
* **ID & Module:** `[M11-03]` — Module 11
* **Status:** `confirmed`
* **Severity / Impact:** `Medium`
* **Exact File Paths & Symbols:**
  * `drawio-desktop/src/main/electron.js :: rendererReq` (`mermaidWriteFile`)
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openVisualMermaidEditor`
  * `mermaid-visual-editor/app/page.tsx :: EditorContent` (`handleMessage`)
* **Root Cause / Rationale:** `mermaidWriteFile` opens destination files with `O_SYNC | O_CREAT | O_WRONLY | O_TRUNC`, truncating existing `.mmd`/`.md` files in place before writing completes. Separately, `openVisualMermaidEditor` attaches a `setTimeout(..., 400)` `iframe.onload` push alongside `MERMAID_EDITOR_READY`, sending `LOAD_MERMAID` twice with wildcard `'*'` targetOrigin and zero `event.source` validation.
* **Concrete Actionable Fix or Patch Spec:** Write to `<child>.<pid>.<ts>.tmp` + `fh.sync()` + `fsProm.rename(tmp, child)` in `mermaidWriteFile`; drop the 400 ms timeout in `openVisualMermaidEditor` in favor of deterministic `MERMAID_EDITOR_READY` handshake with a `pendingCode` ref and `event.source === editorIframe.contentWindow` check.

---

## Module 12: Automation & Agent Readiness (CLI, API, URI & MCP)

### `[M12-01]` — `.mmd` Round-Trip Save-Back Trap Breaks GaussBoard Bridge
* **ID & Module:** `[M12-01]` — Module 12
* **Status:** `confirmed`
* **Severity / Impact:** `High`
* **Exact File Paths & Symbols:**
  * `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js :: App.prototype.readGraphFile`
  * `drawio-desktop/src/main/args.js :: OPTION_DEFS`
  * `drawio-desktop/electron-builder-win.json :: fileAssociations`
  * *(Consumer affected, lives outside this repository: `GaussBoard/electron/mermaid-bridge.cjs` → `openInMermaidManager`)*
* **Root Cause / Rationale:** `GaussBoard` spawns `MermaidApp.exe <tempDir>\gaussboard_diag_<id>.mmd` and uses `fs.watch` expecting edits to save back to that `.mmd` file. However, `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js :: readGraphFile` parses `.mmd`/`.mermaid` into XML and sets `name = stem + '.drawio'` with `modified = false` (no backing `.mmd` path retained), so `Ctrl+S` prompts for a new `.drawio` file and never updates `gaussboard_diag_<id>.mmd`. Additionally, `electron-builder-win.json` lacks a `mermaid-manager://` URI protocol block.
* **Concrete Actionable Fix or Patch Spec:**
  1. Track `originMmdPath` on the diagram session (or pass `--mmd-roundtrip <path>` / `mermaid-manager://open?file=...&xref=...` via `args.js` & `electron.js` `second-instance` handler).
  2. Add a **"Save Back to .mmd"** / `Ctrl+S` hook in `mermaid-visual-editor.js` calling a blessed `mermaidSaveBackMmd` IPC (writing strict UTF-8 without BOM) plus a `mermaid-manager://` scheme declaration in `electron-builder-win.json -> protocols`.

### `[M12-02]` — `cli-anything-drawio` Fails to Discover `MermaidApp.exe` on Windows & Lacks `.mmd` / `--json` Ecosystem Commands
* **ID & Module:** `[M12-02]` — Module 12
* **Status:** `confirmed`
* **Severity / Impact:** `High`
* **Exact File Paths & Symbols:**
  * *(External companion CLI, outside this repository)* `cli_anything/drawio/utils/drawio_backend.py` → `find_drawio`
  * *(External companion CLI, outside this repository)* `cli_anything/drawio/core/export.py` → `EXPORT_FORMATS`, `render`
* **Root Cause / Rationale:** `find_drawio()` searches only `draw.io`, `drawio`, `draw.io.exe` on `PATH` and `/Applications/draw.io.app/...`, ignoring `LOCAL_ECOSYSTEM_REGISTRY` (`apps.mermaidManager.executable` → `MermaidApp.exe`) and `MERMAID_MANAGER_EXE`. Furthermore, `EXPORT_FORMATS` omits `.mmd`/`.mermaid` round-trip, `autofix`, and `detect` actions even though `mermaid-visual-editor.js` already implements them.
* **Concrete Actionable Fix or Patch Spec:**
  1. Patch `find_drawio()` to inspect `MERMAID_MANAGER_EXE`, `LOCAL_ECOSYSTEM_REGISTRY -> apps.mermaidManager.executable`, and `PATH`.
  2. Extract `autoFixSyntaxDetailed`, `detectDiagramType`, `markdownToMindmap`, `renderRadarSvg`, and `renderInfographicSvg` from `mermaid-visual-editor.js` into pure Node-importable modules so `cli-anything-drawio` (and sibling Pentagram apps) can run headless `autofix` / `render-svg` with `--json` on `stdout` and `0`/`1`/`2`/`3` exit codes.

---

## Module 13: External Leverage, OSS Reuse & Ecosystem Harvesting

### `[M13-01]` — Replace Flowchart-Only Regex Parser & Studio `<textarea>` With Bundled Mermaid AST + CodeMirror 6
* **ID & Module:** `[M13-01]` — Module 13
* **Status:** `confirmed`
* **Severity / Impact:** `High`
* **Exact File Paths & Symbols:**
  * `mermaid-visual-editor/lib/parser.ts :: parseMermaidFlowchart`
  * `mermaid-visual-editor/package.json` (`mermaid ^11.12.3`)
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openUniversalStudio`
* **Root Cause / Rationale:** `parseMermaidFlowchart` is a 639-LOC custom regex parser supporting flowcharts only; opening any sequence, state, class, or ER cell into the 2-way visual editor silently keeps the previous/starter graph (`mermaid-visual-editor/app/page.tsx :: handleMessage` checks `res.nodes.length > 0`). Meanwhile, Universal Studio uses a plain `<textarea>` lacking Mermaid syntax highlighting, error gutter markers, or shared undo.
* **Concrete Actionable Fix or Patch Spec:**
  1. **Adopt Library:** Integrate **CodeMirror 6** (`@codemirror/view`, `@codemirror/state`, `codemirror-lang-mermaid`) inside Universal Studio (preserving `appPrompt`/CSP compatibility).
  2. **Harvest OSS Patterns:** Use bundled `mermaid` (`mermaidAPI.getDiagramFromText`) + **`inkeep/visimer`** / **`@excalidraw/mermaid-to-excalidraw`** AST mapping patterns to support State, Class, ER, and Sequence diagram extraction into React Flow, with a clear read-only / code-sync fallback banner for unsupported diagram families.

### `[M13-02]` — Add Automated Unit Test Gate to GitHub Actions & Harvest `--embed-svg-metadata`
* **ID & Module:** `[M13-02]` — Module 13
* **Status:** `confirmed`
* **Severity / Impact:** `Medium`
* **Exact File Paths & Symbols:**
  * `.github/workflows/build.yml :: build-portable`
  * `drawio-desktop/src/main/args.js :: OPTION_DEFS` (`--embed-svg-metadata`, `--embed-diagram`)
* **Root Cause / Rationale:** `.github/workflows/build.yml` packages Windows installers/portable `.exe`s on push to `master` **without running** `drawio-desktop` `npm test` (`src/test/*.test.js`) or `mermaid-visual-editor` tests (`lib/*.test.ts`). Also, draw.io already supports `--embed-svg-metadata` natively (`args.js`), which is unused by Diagrams Hub exports.
* **Concrete Actionable Fix or Patch Spec:** Add a fast pre-build `verify` job in `.github/workflows/build.yml` running `node --check`, `cd drawio-desktop && npm test`, and `node --test mermaid-visual-editor/lib/*.test.ts` (emitting `Mermaid Manager - CI Failure Report.md` on failure), and pass `embedSvgMetadata` + `xref_id` attributes when exporting SVGs to Obsidian / `RAG Manager`.

---

## Module 14: Lateral Features, QoL Upgrades & Pentagram Ecosystem Ripple

### `[M14-01]` — Wire the 5-App Pentagram + `RAG Manager` (`:27130`) Integration Loop
* **ID & Module:** `[M14-01]` — Module 14
* **Status:** `confirmed`
* **Severity / Impact:** `High`
* **Exact File Paths & Symbols:**
  * `drawio-desktop/src/main/electron.js :: rendererReq`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openDiagramsHub`, `openUniversalStudio`, `addDiskFolder`
* **Root Cause / Rationale:** `Mermaid Manager` currently stores workspace items in browser `localStorage` (`mermaidApp_workspace_v1`) and requires manual directory picking (`addDiskFolder`), with zero awareness of `ecosystem-registry.json`, `ecosystem-secrets.json`, `Nihon` Obsidian vault, `RAG Manager :27130`, `DeepTutor :8001`, `CLIProxyAPI :8317`, `Ollama :11434`, or `AnkiConnect :8765`.
* **Concrete Actionable Fix or Patch Spec:**
  1. Add `drawio-desktop/src/main/ecosystem-bridge.cjs` reading `LOCAL_ECOSYSTEM_REGISTRY` & `LOCAL_ECOSYSTEM_SECRETS` (UTF-8 no-BOM).
  2. **Obsidian (`Nihon`) Ripple:** Expose a one-click **"Mount Nihon Vault Diagrams"** preset (pre-blessing `<vaultPath>/Attachments/Diagrams` and `<vaultPath>/Whiteboards`) plus **"Insert into Active Obsidian Note"** (`POST http://127.0.0.1:27125/edit` / `cli-anything-obsidian`) writing `![[diagram.svg]]` + `xref_id`.
  3. **`RAG Manager` (`:27130`) Ripple:** On `mermaidWriteFile` / `.mmd` round-trip save / SVG export, post a fire-and-forget event to `POST http://127.0.0.1:27130/v1/ingest/event` with `{ xref_id, source_app: "mermaid-manager", path, svg_path, mmd_text }` so `RAG Manager` embeds both `.mmd` text and `.svg`/`.png` image via `embeddinggemma-2:440m`.
  4. **Anki & DeepTutor Ripple:** Add **"Export Concept Card to Anki"** (`POST http://127.0.0.1:8765`, attaching PNG/SVG + `mermaid-manager://` backlink) and **"Send to DeepTutor"** + wire `Generate AI Panel` to `CLIProxyAPI :8317` / `Ollama :11434` with context fetched from `RAG Manager :27130`.

### `[M14-02]` — UI/UX Ecosystem Ripple: Minimalist SVGs, A11y Focus Traps, Show/Hide Toggles & Real Disk Folders
* **ID & Module:** `[M14-02]` — Module 14
* **Status:** `confirmed`
* **Severity / Impact:** `Medium`
* **Exact File Paths & Symbols:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: injectNativeToolbarButtons`, `openDiagramsHub`, `openUniversalStudio`
* **Root Cause / Rationale:** Toolbar buttons render raw emojis (`📁`, `✨`, `⚡`, `🕸️`) that look inconsistent across Windows DPI/themes; Hub and Studio modals lack keyboard focus traps and focus restoration on `Escape`; and "New Folder" in the Hub only creates a virtual `localStorage` tag rather than a real directory on disk (`App Created Folders On Disk`).
* **Concrete Actionable Fix or Patch Spec:**
  1. Replace toolbar/action emojis with unified `currentColor` inline SVGs + `aria-label`s.
  2. Add proper `role="dialog"`, `aria-modal="true"`, Tab focus cycling, and opener focus restoration to Hub and Studio modals, plus a collapsible **Show/Hide Advanced Config** drawer for `%%{init:...}%%` theme/curve overrides.
  3. Add `mermaidMakeFolder` IPC (guarded by `mermaidAuthFolder` + `mermaidContainedChild`) and `.mmd`/`.md` drag-and-drop import into Hub/Studio.

---

## Module 15: Phased Execution Plan (For Dedicated `Mermaid Manager` Implementation Chat)

1. **Phase 1 — Stability & Round-Trip Fixes:** Atomic temp-rename in `mermaidWriteFile`; fix `.mmd` round-trip save-back for GaussBoard (`originMmdPath` / `--mmd-roundtrip`); remove `400 ms` race in `openVisualMermaidEditor` + enforce `event.source` check; add test stage to `.github/workflows/build.yml`.
2. **Phase 2 — Modularization & Headless Core:** Extract syntax auto-fixer and radar/infographic SVG engines into pure headless ESM modules (`--json` CLI callable); split `mermaid-visual-editor.js` into bundled submodules under `plugins/mermaid-studio/`.
3. **Phase 3 — Studio/Hub UX & OSS Upgrades:** Swap Studio `<textarea>` for CodeMirror 6; expand React Flow AST parser via bundled `mermaid` API; replace emojis with `currentColor` SVGs; add focus traps and `mermaidMakeFolder`.
4. **Phase 4 — Pentagram & `RAG Manager` Bridges:** Register `mermaid-manager://` URI scheme; add `ecosystem-bridge.cjs` (`Nihon` auto-mount, `RAG Manager :27130` event push, `--embed-svg-metadata` + `xref_id`, Obsidian `:27125` / Anki `:8765` / DeepTutor `:8001` actions, AI panel via `CLIProxyAPI :8317` / `RAG Manager`); patch `cli-anything-drawio` `find_drawio()`.
