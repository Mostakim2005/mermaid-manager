# Phased Implementation Plan & Audit Roadmap (`docs/modules/implementation-plan.md`)
> Authoritative Modules 11–15 audit findings, pending wishlist upgrades, and phased execution plan for `Mermaid Manager` (`MermaidApp Studio`), aligned with `@contract :: pentagram-interop`, `@contract :: discovery-and-security`, and `@pc-manager/initiatives/pentagram-rag-completion.md`.

## 1. Current Baseline vs. Pending Work
* **Already Landed (commit `06c885a`):**
  * Pure IPC validators extracted into `drawio-desktop/src/main/mermaid-ipc.js :: reqMermaidName`, `:: assertMermaidReadExt`, `:: assertMermaidWriteExt`, `:: assertMermaidWriteSize`, `:: resolveNextAssetRedirect`.
  * `mermaidMakeFolder` main-process IPC (`drawio-desktop/src/main/electron.js :: mermaidMakeFolder`) and `ipcMakeDiskFolder` plugin helper (`drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: ipcMakeDiskFolder`).
  * Deterministic `MERMAID_EDITOR_READY` handshake (replacing the old 400 ms `iframe.onload` timer race) and `npm test` verification gate inside `.github/workflows/build.yml`.
  * Hub disk write-back (`saveDiagramToFolder`) and deletion (`deleteDiagramFromHub`) for blessed PC folders.
* **Still Pending:** Everything in Modules 11–14 below that is not listed above (atomic `.tmp` rename in `mermaidWriteFile`, `.mmd` round-trip save-back for GaussBoard, plugin modularization + headless `--json` SVG/autofix modules, CodeMirror 6 + AST parser expansion, `currentColor` SVGs + a11y focus traps + Hub "New Folder on Disk" UI, `Generate AI Panel`, and all Phase 4 Pentagram + `RAG Manager` bridges).

---

## 2. Module 11–14 Audit Findings & Design Specs

### `[M11-01]` — Keep Flattened `drawio-desktop` Fork (External Plugin Rejected)
* **Severity / Status:** High — **Locked Architecture** (`scripts/check-upstream.cjs`)
* **Target Anchors:** `drawio-desktop/src/main/electron.js :: rendererReq`, `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js :: App.prototype.readGraphFile`
* **Rationale:** Upstream `electron.js` hardcodes `isPluginsEnabled` to `false`, and core features (`Diagrams & Folders Hub` disk access and offline `/_next/` hydration of `mermaid-visual-editor`) require custom main-process IPC and request interception. Never extract to an external plugin.

### `[M11-02]` — Split 4,227-LOC `mermaid-visual-editor.js` Monolith *(Pending)*
* **Severity / Status:** Medium — **Pending (Phase 2)**
* **Target Anchors:** `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: initMermaidStudioPlugin`
* **Fix Spec:** Decompose `mermaid-visual-editor.js` into modular TypeScript/ESM files under `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-studio/` and bundle them into `plugins/mermaid-visual-editor.js` during `scripts/sync-visual-editor.cjs` while preserving `window.__mermaidStudioPluginInitialized` and single-line upstream load hooks.

### `[M11-03]` — Atomic Disk Writes & Strict `postMessage` Origin/Source Check *(Pending)*
* **Severity / Status:** Medium — **Pending (Phase 1)**
* **Target Anchors:** `drawio-desktop/src/main/electron.js :: rendererReq`, `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openVisualMermaidEditor`, `mermaid-visual-editor/app/page.tsx :: handleMessage`
* **Fix Spec:** Replace `O_SYNC | O_CREAT | O_WRONLY | O_TRUNC` in `mermaidWriteFile` with `<child>.<pid>.<ts>.tmp` + `fh.sync()` + `fsProm.rename(tmp, child)`. Enforce `event.source === editorIframe.contentWindow` and explicit target origin checks on `LOAD_MERMAID`/`MERMAID_SYNC`.

### `[M12-01]` — `.mmd` Round-Trip Save-Back for GaussBoard + `mermaid-manager://` Scheme *(Pending)*
* **Severity / Status:** High — **Pending (Phase 1 & Phase 4)**
* **Target Anchors:** `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js :: App.prototype.readGraphFile`, `drawio-desktop/src/main/args.js :: OPTION_DEFS`, `drawio-desktop/electron-builder-win.json`
* **Fix Spec:** `GaussBoard/electron/mermaid-bridge.cjs` spawns `MermaidApp.exe <tempDir>\gaussboard_diag_<id>.mmd` and watches for `.mmd` saves, but `readGraphFile` currently renames opened `.mmd` files to `<stem>.drawio` with `modified = false`. Track `originMmdPath` (supporting `--mmd-roundtrip <path>` and `mermaid-manager://open?file=...&xref=...`), wire **"Save Back to .mmd"** / `Ctrl+S` via a blessed `mermaidSaveBackMmd` IPC (UTF-8 without BOM), and register `mermaid-manager://` in `electron-builder-win.json`.

### `[M12-02]` — Headless Core & `cli-anything-drawio` Discovery / `--json` Parity *(Pending)*
* **Severity / Status:** High — **Pending (Phase 2 & Phase 4)**
* **Fix Spec:** Extract `autoFixSyntaxDetailed`, `detectDiagramType`, `markdownToMindmap`, `renderRadarSvg`, and `renderInfographicSvg` from `mermaid-visual-editor.js` into pure Node-importable ESM modules callable headlessly with `--json` on `stdout` and `0`/`1`/`2`/`3` exit codes. In sibling `cli-anything-drawio` (`find_drawio()`), resolve `MERMAID_MANAGER_EXE` and `ecosystem-registry.json -> apps.mermaidManager.executable`.

### `[M13-01]` — Replace Flowchart Regex Parser & Studio `<textarea>` With Bundled Mermaid AST + CodeMirror 6 *(Pending)*
* **Severity / Status:** High — **Pending (Phase 3)**
* **Target Anchors:** `mermaid-visual-editor/lib/parser.ts :: parseMermaidFlowchart`, `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openUniversalStudio`
* **Fix Spec:** Integrate CodeMirror 6 (`@codemirror/view`, `@codemirror/state`, `codemirror-lang-mermaid`) inside Universal Studio (preserving CSP and `appPrompt`). Use bundled `mermaid` AST extraction (`mermaidAPI.getDiagramFromText`) + `visimer` / `@excalidraw/mermaid-to-excalidraw` mapping patterns for State, Class, ER, and Sequence diagrams with a clear code-sync fallback banner for unsupported families.

### `[M13-02]` — Harvest `--embed-svg-metadata` + `xref_id` on SVG Export *(Pending)*
* **Severity / Status:** Medium — **Pending (Phase 4)**
* **Target Anchors:** `drawio-desktop/src/main/args.js :: OPTION_DEFS`
* **Fix Spec:** Pass `embedSvgMetadata` and `xref_id` attributes when exporting SVGs for Obsidian `Nihon` and `RAG Manager`.

### `[M14-01]` — Wire the 5-App Pentagram + `RAG Manager` (`:27130`) Integration Loop *(Pending)*
* **Severity / Status:** High — **Pending (Phase 4)**
* **Target Anchors:** `drawio-desktop/src/main/electron.js :: rendererReq`, `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openDiagramsHub`, `:: openUniversalStudio`, `:: addDiskFolder`
* **Fix Spec:**
  1. Add `drawio-desktop/src/main/ecosystem-bridge.cjs` reading `%USERPROFILE%\.local\share\ecosystem-registry.json` & `%USERPROFILE%\.local\share\ecosystem-secrets.json` (UTF-8 no-BOM).
  2. **Obsidian (`Nihon`) Ripple:** One-click **"Mount Nihon Vault Diagrams"** preset (pre-blessing `<vaultPath>/Attachments/Diagrams` and `<vaultPath>/Whiteboards`) + **"Insert into Active Obsidian Note"** (`POST http://127.0.0.1:27125/edit` / `cli-anything-obsidian`) writing `![[diagram.svg]]` + `xref_id`.
  3. **`RAG Manager` (`:27130`) Ripple:** On `mermaidWriteFile` / `.mmd` round-trip save / SVG export, fire-and-forget `POST http://127.0.0.1:27130/v1/ingest/event` with `{ xref_id, source_app: "mermaid-manager", path, svg_path, mmd_text }`.
  4. **Anki, DeepTutor & Generate AI Panel:** Add **"Export Concept Card to Anki"** (`POST http://127.0.0.1:8765`, PNG/SVG + `mermaid-manager://` backlink), **"Send to DeepTutor"**, and the deferred **Generate AI Panel** (model picker via `CLIProxyAPI :8317` / `Ollama :11434` grounded by `RAG Manager :27130`, injecting into `openUniversalStudio`).

### `[M14-02]` — UI/UX Polish, A11y Focus Traps & Hub "New Folder on Disk" UI *(Pending)*
* **Severity / Status:** Medium — **Pending (Phase 3)**
* **Target Anchors:** `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: injectNativeToolbarButtons`, `:: openDiagramsHub`, `:: openUniversalStudio`, `:: ipcMakeDiskFolder`
* **Fix Spec:**
  1. Replace toolbar/action emojis with unified `currentColor` inline SVGs + `aria-label`s.
  2. Add `role="dialog"`, `aria-modal="true"`, Tab focus cycling, and opener focus restoration to Hub/Studio modals, plus a collapsible **Show/Hide Advanced Config** drawer for `%%{init:...}%%`.
  3. Wire Hub **"New Folder on Disk"** UI to existing `mermaidMakeFolder` IPC (`ipcMakeDiskFolder`) and add `.mmd`/`.md` drag-and-drop import into Hub/Studio.

---

## 3. Phased Execution Plan
1. **Phase 1 — Stability & Round-Trip Fixes:** Atomic temp-rename in `mermaidWriteFile`; `.mmd` round-trip save-back for GaussBoard (`originMmdPath` / `--mmd-roundtrip` / `mermaidSaveBackMmd`); strict `event.source` check on iframe `postMessage`.
2. **Phase 2 — Modularization & Headless Core:** Extract syntax auto-fixer and radar/infographic SVG engines into pure headless ESM modules (`--json` CLI callable); split `mermaid-visual-editor.js` into bundled submodules under `plugins/mermaid-studio/`.
3. **Phase 3 — Studio/Hub UX & OSS Upgrades:** Swap Studio `<textarea>` for CodeMirror 6; expand React Flow AST parser via bundled `mermaid` API; replace emojis with `currentColor` SVGs; add focus traps, `%%{init:...}%%` drawer, drag-and-drop import, and Hub "New Folder on Disk" UI.
4. **Phase 4 — Pentagram & `RAG Manager` Bridges:** Register `mermaid-manager://` URI scheme; add `ecosystem-bridge.cjs` (`Nihon` auto-mount, `RAG Manager :27130` event push, `--embed-svg-metadata` + `xref_id`, Obsidian `:27125` / Anki `:8765` / DeepTutor `:8001` actions, optional `Generate AI Panel` via `CLIProxyAPI :8317` / `RAG Manager`); patch `cli-anything-drawio` `find_drawio()`.

## 4. Verification Checklist
* `node --check drawio-desktop/src/main/electron.js` & `node --check drawio-desktop/src/main/mermaid-ipc.js` & `node --check drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js`
* `cd drawio-desktop && npm test`
* `node --test mermaid-visual-editor/lib/*.test.ts`
* `node scripts/sync-visual-editor.cjs`
* `node scripts/verify-ipc-integration.mjs drawio-desktop`
* `python scripts/validate-repo.py`
