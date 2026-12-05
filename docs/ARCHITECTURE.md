# System Architecture (`ARCHITECTURE.md`)
> Plain-English visual map of how the app works, why we chose each tool, and step-by-step recipes for adding new features.

## 1. High-Level Visual System Map

```mermaid
flowchart TB
    subgraph Host["draw.io Desktop Host (Electron 44)"]
        MAIN["Main Process<br/>electron.js<br/>(IPC + path security)"]
        WEBAPP["draw.io Webapp (mxGraph)"]
        PLUGIN["Mermaid Studio Plugin<br/>plugins/mermaid-visual-editor.js"]
        WEBAPP --> PLUGIN
    end

    subgraph Editor["2-Way Visual Editor (Next.js static export)"]
        RF["React Flow Canvas<br/>+ Zustand store"]
        SER["serializer.ts / parser.ts"]
        RF --> SER
    end

    subgraph Storage["Persistence"]
        LS[("localStorage<br/>mermaidApp_workspace_v1")]
        DISK[("Blessed PC Folders<br/>.mmd / .md / .drawio")]
    end

    USER("User") --> WEBAPP
    PLUGIN -->|"postMessage bridge<br/>LOAD_MERMAID / GET_MERMAID / MERMAID_SYNC"| RF
    PLUGIN -->|"prompt-free dialogs,<br/>SVG screenshots"| WEBAPP
    PLUGIN --> LS
    RF -->|"iframe msg"| PLUGIN
    PLUGIN -->|"mermaidListFolder / ReadFile /<br/>WriteFile / DeleteFile"| MAIN
    MAIN -->|"realpath + blessed-path checks"| DISK
```

## 2. Tech Stack & Why We Chose It

| Layer | Tool / Library | Plain-English Reason Why |
| --- | --- | --- |
| Host / UI | draw.io Desktop fork (Electron 44 + mxGraph) | Full diagram editor for free; our features inject as one plugin |
| Visual editor | Next.js 16 static export + @xyflow/react 12 + Zustand + dagre | Drag-and-drop canvas that exports to plain `.html`/`.js` loads inside draw.io over `file://` |
| Diagram engine | mermaid 11.12 (inside draw.io's own parser) | Keeps diagrams as editable text and matches draw.io's native Mermaid rendering |
| Disk access | Electron IPC (rendererReq actions) | The web sandbox cannot touch the disk; the main process enforces draw.io's blessed-path security model |
| Cloud builds | GitHub Actions windows-latest + electron-builder | Free cloud compile of the portable `.exe` on every tag; nothing heavy stored in Git |
| Package manager | pnpm (editor), npm (drawio-desktop) | Matches each upstream project's own tooling |

## 3. Core Subsystems & Engineering Tricks

### Plugin Injection Lifecycle
The whole studio injects as a single webapp plugin that draw.io loads after its async bootstrap, guarded by a window-global flag so palettes and buttons register exactly once.
* **How It Works (Plain English):** `ElectronApp.js` calls the plugin right after `App.initPluginCallback()`; the plugin guards with `window.__mermaidStudioPluginInitialized` and stamps `ui.sidebar._customMermaidPalettesAdded` before adding palette functions.
* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: initMermaidStudioPlugin`
  * `drawio-desktop/drawio/src/main/webapp/js/diagramly/ElectronApp.js :: initPluginCallback`

### Two Way PostMessage Bridge
The React editor lives in an iframe and talks to the plugin through four message types so the canvas and the Mermaid text never drift apart.
* **How It Works (Plain English):** `MERMAID_EDITOR_READY` → parent pushes selected cell code with `LOAD_MERMAID`; user edits; `GET_MERMAID` asks the editor to reply with `MERMAID_SYNC`; `Apply to Draw.io Canvas` converts the text into real mxCells.
* **Data Flow Diagram:**

```mermaid
sequenceDiagram
    participant U as User
    participant P as Plugin (host)
    participant E as Editor iframe
    U->>P: Click "2-Way Visual Editor"
    P->>E: LOAD_MERMAID (selected cell code)
    U->>E: Drag nodes / connect edges
    E->>E: serialize() live .mmd
    U->>P: Click "Apply to Draw.io Canvas"
    P->>E: GET_MERMAID
    E->>P: MERMAID_SYNC (syntax)
    P->>U: draw.io cells on canvas
```

* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: openVisualMermaidEditor`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: applyMermaidToCanvas`
  * `mermaid-visual-editor/app/page.tsx :: handleMessage`

### Blessed Path IPC Disk Access
The hub's disk powers go through five main-process actions that only trust folders the user picked in the native dialog, re-deriving every child path safely on the trusted side.
* **How It Works (Plain English):** `showOpenDialog` blesses the picked folder (persisted in `%APPDATA%\draw.io\config.json` under `blessedPaths`). Each IPC call (`mermaidListFolder`, `mermaidReadFile`, `mermaidWriteFile`, `mermaidDeleteFile`, `mermaidMakeFolder`) re-checks the blessing with native realpaths, sanitizes the child name (no `..`, no separators, no Windows device names including multi-dot variants), keeps it inside the folder, and enforces UTF-8 byte-length caps (5 MB) plus strict read/write/delete extension allow-lists.
* **Data Flow Diagram:**

```mermaid
sequenceDiagram
    participant H as Hub (renderer)
    participant M as Main process
    participant F as Disk folder
    H->>M: mermaidListFolder(folder)
    M->>M: assertReadablePath + realpath
    M->>F: readdir (mmd/md/markdown only)
    F-->>M: entries
    M-->>H: [{name, size, mtime}]
    H->>M: mermaidReadFile(folder, name)
    M->>M: sanitize name + read ext allow-list + containment check
    M->>F: readFile (≤5 MB, utf8)
    F-->>M: text
    M-->>H: Mermaid source
```

* **Code Anchors:**
  * `drawio-desktop/src/main/mermaid-ipc.js :: reqMermaidName`
  * `drawio-desktop/src/main/mermaid-ipc.js :: assertMermaidReadExt`
  * `drawio-desktop/src/main/mermaid-ipc.js :: assertMermaidWriteExt`
  * `drawio-desktop/src/main/mermaid-ipc.js :: assertMermaidWriteSize`
  * `drawio-desktop/src/main/mermaid-ipc.js :: resolveNextAssetRedirect`
  * `drawio-desktop/src/main/electron.js :: mermaidAuthFolder`
  * `drawio-desktop/src/main/electron.js :: mermaidContainedChild`
  * `drawio-desktop/src/main/electron.js :: mermaidMakeFolder`
  * `drawio-desktop/src/main/electron.js :: assertWritablePath`
  * `drawio-desktop/src/main/electron.js :: assertReadablePath`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: pickDiskFolder`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: scanDiskFolder`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: saveDiagramToFolder`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: deleteDiagramFromHub`

### Contrast Safe SVG Pipeline
Every SVG the studio previews has its `light-dark()` pairs resolved with paren-aware parsing and its `color-scheme` pinned, so OS dark mode can never invert text on a light canvas.
* **How It Works (Plain English):** draw.io emits `fill: light-dark(a, b)` with commas inside `rgb(...)`. A naive comma split mangles them. `splitLightDarkArgs` walks the args with parenthesis depth, picks the value for the canvas being drawn on, and rewrites `color-scheme` to match.
* **Code Anchors:**
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: resolveLightDarkCss`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: splitLightDarkArgs`
  * `drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js :: isDarkMode`

### Visual Editor Bundle Sync
A sync script builds the Next.js editor and atomically swaps it into the webapp, keeping absolute `/_next/` URLs so the Turbopack runtime can still find its chunks over `file://`.
* **How It Works (Plain English):** Build → verify every referenced chunk exists on disk → stage a fresh copy → swap the directory in one rename → re-check for stale chunks. `electron.js` redirects valid `/_next/static/*` requests into the bundled folder via `resolveNextAssetRedirect` and cancels malformed/traversal requests.
* **Code Anchors:**
  * `drawio-desktop/src/main/electron.js :: onBeforeRequest`
  * `drawio-desktop/src/main/mermaid-ipc.js :: resolveNextAssetRedirect`
  * `scripts/sync-visual-editor.cjs` (atomic `fs.renameSync` swap)

## 4. Verification & Health Checks

### Automated Check Suite
Commands every AI must run to prove nothing broke before committing.

* **Syntax gates (main process + plugin):**
  `node --check drawio-desktop/src/main/electron.js`
  `node --check drawio-desktop/src/main/mermaid-ipc.js`
  `node --check "drawio-desktop/drawio/src/main/webapp/plugins/mermaid-visual-editor.js"`
* **Host & Auto-Fixer unit tests:** `cd drawio-desktop && npm test`
* **Editor build:** `node scripts/sync-visual-editor.cjs` (builds with Next/Turbopack, fails on missing chunks)
* **Editor unit tests:** `cd mermaid-visual-editor && node --test lib/*.test.ts`
* **End-to-end app regression (real Electron over CDP):** `node scripts/verify-ipc-integration.mjs drawio-desktop` — uses an isolated temp profile and asserts hydration, hub dialogs, IPC round-trip, and security refusals
* **Packaged exe regression:** `node scripts/verify-packaged-exe.mjs releases`
* **Portable + installer packaging:** `cd drawio-desktop; node ./sync.cjs; $env:DRAWIO_UNSIGNED='true'; npx electron-builder --config electron-builder-win.json --publish never` (produces both `-Portable.exe` and `-Setup.exe`)

## 5. Repository, Licensing & Cloud Build

### Single Repo Source with Auto Versioned Cloud Releases
One Git repository (no submodules); every app-code push to `master` auto-bumps the version, creates the tag, and publishes both the portable `.exe` and the Windows installer from `windows-latest`.

* **Repository:** <https://github.com/Mostakim2005/mermaid-manager> (default branch `master`).
* **Why flattened:** the old root repo stored `drawio-desktop/` and `mermaid-visual-editor/` only as gitlinks and had no `.gitmodules`, so a cloud runner could never check them out. Both nested repos (and `drawio-desktop/drawio`, upstream's submodule) are now ordinary source directories. The nested `.git` folders were preserved in `..\MermaidApp-git-backup\` on the build PC.
* **Deliberately not in Git:** `node_modules/`, `releases/`, `dist/`, `win-unpacked/`, `.next/`, `out/`, `resources/` (cloned companion tools), logs and `.env` files.
* **Version rule (release tag is the source of truth):** on a push to `master` the workflow takes the newest `v*` tag, compares it with `drawio/VERSION`, and uses the next patch (or `drawio/VERSION` when that is newer). It stamps that number into `package.json` after `sync.cjs`, builds, and lets the release create the tag. Pushing a `v*` tag rebuilds that exact version; `workflow_dispatch` can take an explicit version.
* **Two artifacts per release:** `MermaidApp-draw.io-v<version>-Portable.exe` (no install) and `MermaidApp-draw.io-v<version>-Setup.exe` (per-user NSIS wizard, no admin rights, Start Menu + Desktop shortcuts, optional install folder).
* **Licensing:** root `LICENSE` is GNU General Public License v3.0 (GPL-3.0-only), harmonizing with vendored `drawio-desktop/` (GPL-3.0-only). Subcomponents retain permissive compatible licenses: `drawio-desktop/drawio/` Apache-2.0, `mermaid-visual-editor/` MIT. All credits are in `THIRD_PARTY_NOTICES.md`.

```mermaid
flowchart LR
    PUSH["push to master<br/>(app code changed)"] --> VER["work out version<br/>newest tag + 1 patch"]
    VER --> STAMP["stamp package.json"]
    STAMP --> BUILD["electron-builder<br/>portable + nsis"]
    BUILD --> PORT["...-Portable.exe"]
    BUILD --> SETUP["...-Setup.exe"]
    PORT --> REL["GitHub Release<br/>creates tag vX.Y.Z"]
    SETUP --> REL
```

* **Code Anchors:**
  * `drawio-desktop/sync.cjs :: disableUpdate`
  * `drawio-desktop/electron-builder-win.json` (`win.target`, `nsis.artifactName`)
  * `.github/workflows/build.yml` (`build-portable`)

## 6. Recipes: How to Add New Things Safely

* **To add a new toolbar button:** edit `plugins/mermaid-visual-editor.js` -> `injectNativeToolbarButtons` (use class `mermaid-tb-btn`; reuse `openUniversalStudio`/`openVisualMermaidEditor` for actions).
* **To add a new diagram type to the Studio:** extend `detectDiagramType` with a new header regex, then add a render branch in `renderCurrentCode` (mirror the radar/infographic engines for custom SVG renderers).
* **To add a new auto-fix rule:** append a repair function in the auto-fixer section, register it in the ordered `steps` list of `autoFixSyntaxDetailed`, and keep it idempotent (running it twice must not change output).
* **To add a new IPC disk action:** follow the `mermaidWriteFile` pattern — `reqStr` every argument, route through `mermaidAuthFolder` + `mermaidContainedChild`, and cap content size.
* **To add a new hub folder type:** extend the folder object in `addDiskFolder`, guard rendering with a `kind` check like `isDiskFolder`, and update the delete/rescan branches in `renderHubView`.
* **To rebuild everything after changing the visual editor:** `node scripts/sync-visual-editor.cjs` then re-run the verification suite above; never hand-copy `out/` into the webapp.

## 7. Upstream Tracking & Feature Merging Protocol

The repository tracks upstream projects via dedicated Git remotes configured with `--no-tags` to prevent upstream tag pollution of our release versioning pipeline:

| Remote Name | Upstream Repository | Local Target Subdirectory |
|---|---|---|
| `upstream-drawio` | `https://github.com/jgraph/drawio-desktop.git` | `drawio-desktop/` |
| `upstream-drawio-core` | `https://github.com/jgraph/drawio.git` | `drawio-desktop/drawio/` |
| `upstream-editor` | `https://github.com/saketkattu/mermaid-visual-editor.git` | `mermaid-visual-editor/` |

### One-Command Upstream Health & Commit Inspection
Run the diagnostic script to fetch and inspect recent commits and version deltas:
```bash
node scripts/check-upstream.cjs
```

### Recipes to Inspect & Selectively Merge Features

1. **Diff local files against upstream:**
   ```bash
   git diff upstream-drawio/dev:src/main/electron.js drawio-desktop/src/main/electron.js
   ```

2. **Selectively apply an upstream commit to a subdirectory:**
   ```bash
   git diff <COMMIT_HASH>^! | git apply --directory=drawio-desktop/
   ```

## 8. Productizable Interop Standard & Ecosystem Contracts
* **Planned Pentagram & RAG Bridges:** See [implementation-plan.md](modules/implementation-plan.md) for `.mmd` round-trip save-back (`GaussBoard`), `mermaid-manager://` URI registration, `ecosystem-bridge.cjs`, and `RAG Manager` (`:27130`) / `Obsidian` (`:27125`) / `AnkiConnect` (`:8765`) / `DeepTutor` (`:8001`) integrations.
* **Cross-Repo Contract Links:** `@contract :: pentagram-interop`, `@contract :: discovery-and-security`, `@contract :: topology-and-ports` (`@pc-manager/contracts/pentagram-interop.md`, `@pc-manager/initiatives/pentagram-rag-completion.md`).
