# Product Intent & Feature Map (`PRODUCT.md`)
> The permanent source of truth for what the user wants the app to do and feel like, independent of how the code is currently implemented.

## 1. Core Vision & User Experience Intent
* **What This App Does (Plain English):** MermaidApp Studio (repo name **Mermaid-Manager**) is a fully offline Windows diagramming suite: draw.io Desktop fused with a two-way visual Mermaid drag-and-drop editor, a universal paste-code-to-diagram studio, and a diagrams/folders workspace hub that manages real folders on the user's PC.
* **How It Must Feel to Use:** Native draw.io light/dark styling everywhere (no white-on-white or dark-on-dark text), instant startup from a single portable `.exe`, zero subscriptions/accounts/telemetry, and every Mermaid diagram stays editable text that round-trips between code and canvas.

## 2. Active Features (Do Not Break)

### Two Way Visual Mermaid Editor
A floating drag-and-drop canvas where nodes, edges and subgraphs can be edited visually and the Mermaid source syncs both ways with the draw.io canvas.
* **User Intention (Non-Negotiable):** Every toolbar button (`+ Node`, `+ Add Shape`, `+ Subgraph`, `Import Code`, `Copy .mmd`, `Sync to Draw.io`) must respond instantly; the canvas pre-loads a starter flowchart; a built-in **?** help panel teaches the workflow without leaving the app.
* **Visual / UI Behavior:** Floating mxWindow over draw.io; neu-styled toolbar; right inspector with object/diagram settings and live `.mmd` preview.
* **Code Anchors:**
  * `mermaid-visual-editor/components/Canvas.tsx :: CanvasInner`
  * `mermaid-visual-editor/components/Canvas.tsx :: DEFAULT_STARTER_FLOWCHART`
  * `mermaid-visual-editor/components/TopToolbar.tsx :: TopToolbar`
  * `mermaid-visual-editor/components/HelpPanel.tsx :: HelpPanel`
  * `mermaid-visual-editor/lib/store.ts :: useFlowStore`
  * `mermaid-visual-editor/lib/parser.ts :: parseMermaidFlowchart`

### Universal Code to Diagram Studio
A split-pane modal that auto-detects 22+ diagram syntaxes from pasted code, renders a live preview, and repairs broken Mermaid with an explained one-click fixer.
* **User Intention (Non-Negotiable):** Paste anything (Mermaid, PlantUML, Markdown outline, radar/infographic DSL) and see it rendered; the Auto-Fix button must say *what it repaired* in plain English, never rewrite code blindly.
* **Visual / UI Behavior:** Resizable splitter, collapsible code pane, light/dark preview toggle, status bar with an inline Auto-Fix prompt on syntax errors.
* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openUniversalStudio`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: renderCurrentCode`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: detectDiagramType`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: autoFixSyntaxDetailed`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: applyAutoFixAndReport`

### Mermaid Syntax Auto Fixer
An ordered, diagram-family-aware repair pipeline that fixes fenced code, smart quotes, broken arrows, unquoted labels, unclosed brackets/subgraphs and unbalanced quotes — idempotently, with a human-readable report.
* **User Intention (Non-Negotiable):** Never silently mangle working code; sequence/class/state diagrams must pass through untouched; repeated clicks must not keep changing the code.
* **Visual / UI Behavior:** `🔧 Auto-Fix Syntax` in the studio toolbar and `Auto-Fix Now` in the error status bar.
* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: autoFixSyntaxDetailed`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: mermaidFamily`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: repairArrows`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: repairUnquotedLabels`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: repairSubgraphs`

### Diagrams and Folders Workspace Hub
A folder-tree workspace with live-preview cards, grid/list views, favorites, and a default save folder — including real folders on the user's PC holding `.mmd`/`.md` Mermaid files.
* **User Intention (Non-Negotiable):** Creating a folder, saving a diagram, or deleting anything must always work through in-app dialogs (never native `prompt()`); PC folders are imported through the native directory picker and stay authorized across launches; files on disk are never deleted when a folder is removed from the hub.
* **Visual / UI Behavior:** Sidebar (Dashboard / Favorites / Folders with counts), card grid with SVG previews, `🖿 Add PC folder`, `⟳ Rescan`, `⚙ Default save folder` selector.
* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openDiagramsHub`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: renderHubView`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: addDiskFolder`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: refreshDiskFolder`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: getDefaultFolderId`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: inAppDialog`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: appPrompt`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: appConfirm`

### Electron Disk Access over IPC
Five main-process IPC actions let the hub list/read/write/delete Mermaid files and create subdirectories in folders the user authorized through the native picker, with the same symlink/extension/size protections as draw.io itself.
* **User Intention (Non-Negotiable):** The renderer is semi-untrusted: only folders blessed via the native dialog are readable/writable; grants persist across launches; traversal (`..`), reserved device names (`CON`, `CON.foo.mmd`), non-text extensions and >5 MB UTF-8 payloads are refused.
* **Visual / UI Behavior:** Invisible to the user except through the hub's PC-folder buttons and disk-backed diagram save/delete actions.
* **Code Anchors:**
  * `drawio-desktop/src/main/mermaid-ipc.js :: reqMermaidName`
  * `drawio-desktop/src/main/mermaid-ipc.js :: assertMermaidReadExt`
  * `drawio-desktop/src/main/mermaid-ipc.js :: assertMermaidWriteExt`
  * `drawio-desktop/src/main/mermaid-ipc.js :: assertMermaidWriteSize`
  * `drawio-desktop/src/main/electron.js :: mermaidAuthFolder`
  * `drawio-desktop/src/main/electron.js :: mermaidContainedChild`
  * `drawio-desktop/src/main/electron.js :: mermaidMakeFolder`
  * `drawio-desktop/src/main/electron.js :: rendererReq`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: saveDiagramToFolder`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: deleteDiagramFromHub`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: ipcMakeDiskFolder`

### Native Drawio Toolbar and Side Panels
Native-styled toolbar buttons (Diagrams, Paste Code → Auto-Render, 2-Way Visual Editor, Quick Templates) plus `«`/`»` collapse tabs for distraction-free diagramming.
* **User Intention (Non-Negotiable):** Buttons must follow draw.io light/dark theme and never duplicate (guarded single registration).
* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: injectNativeToolbarButtons`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: setupSidePanelCollapsers`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: injectCustomStyles`

### Portable EXE, Windows Installer and Auto Versioned Cloud Releases
Every release ships two unsigned files — a no-install portable `.exe` and a per-user Windows installer — built automatically in the cloud with an auto-bumped version tag.
* **User Intention (Non-Negotiable):** Both download styles must exist on every release; the installer must work without admin rights and create Start Menu/Desktop shortcuts; no code signing for personal builds; binaries never committed to Git.
* **Versioning Rule:** The release tag is the source of truth. A push to `master` that changes app code bumps the patch after the newest tag (or adopts `drawio/VERSION` if newer), stamps it into the app, creates the tag, and publishes the release. A pushed `v*` tag rebuilds exactly that version.
* **Repository Rule:** Public repo <https://github.com/Mostakim2005/mermaid-manager>.
* **Code Anchors:**
  * `drawio-desktop/electron-builder-win.json` (targets `portable` + `nsis`, `nsis.artifactName`)
  * `drawio-desktop/build/sign-trusted.mjs` (personal-build skip)
  * `scripts/sync-visual-editor.cjs` (build + atomic bundle swap)
  * `scripts/verify-ipc-integration.mjs` (CDP end-to-end regression)
  * `scripts/verify-packaged-exe.mjs` (packaged-exe regression)
  * `.github/workflows/build.yml` (`build-portable`)

### Deduplicated Spider Radar & Infographic SVG Engines
Native vector SVG engines for 5/6/8-axis radar charts and KPI process cards that render directly into draw.io shapes with guarded single palette registration.
* **User Intention (Non-Negotiable):** Quantitative spider/radar webs and infographic flows generate directly from DSL or preset templates without duplicating sidebar stencil palettes across reload cycles.
* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: renderRadarSvg`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: renderInfographicSvg`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: addPaletteFunctions`

## 3. Planned Features & App-Merge Wishlist
*(Full phased execution specs, Modules 11–14 audit findings, and verification gates live in [implementation-plan.md](modules/implementation-plan.md).)*

### Generate AI Panel
A chat-style Generate panel with a model picker (DeepSeek, Gemini, …) connectable either through `CLIProxyAPI` (`:8317`), `Ollama` (`:11434`), or installed harness CLIs, generating Mermaid into the Studio.
* **User Intention:** Describe a diagram in words and get editable Mermaid; switch models freely.
* **Status:** Deferred by user (not yet in codebase).

### App Created Folders On Disk UI
Wire the Hub "New Folder" UI option to create real directories on disk under a blessed parent folder using the existing `mermaidMakeFolder` IPC and `ipcMakeDiskFolder` helper.
* **User Intention:** Folders created in the app should live on disk alongside PC-imported ones.
* **Status:** Main-process IPC and plugin helper exist; Hub UI wiring pending.

### Pentagram, RAG Manager & `.mmd` Round-Trip Bridges
Support `.mmd` round-trip save-back for `GaussBoard`, `mermaid-manager://` URI protocol, `ecosystem-bridge.cjs`, `Nihon` vault preset, `RAG Manager :27130` ingest events, `--embed-svg-metadata` + `xref_id`, CodeMirror 6 + AST parser expansion, and `mermaid-visual-editor.js` modularization per `@contract :: pentagram-interop`.
* **User Intention:** Make Mermaid Manager a seamless, first-class Pentagram peer with zero-BOM disk safety and live cross-app search.
