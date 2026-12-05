# Operations Runbook & CLI Guide (`RUNBOOK.md`)
Milestone operations guide for `Mermaid Manager` (`MermaidApp Studio`) covering visual-editor bundle sync, CDP/EXE verification, syntax checks, and recovery. *(Pending Phases 1–4 upgrades live in [implementation-plan.md](modules/implementation-plan.md).)*

## 1. Quickstart Commands
* **Health Check (Human):** `.\doctor.bat`
* **Health Check (JSON):** `.\doctor.bat --json`
* **Smoke Check:** `.\doctor.bat --smoke`
* **Save Diagnostic Report:** `.\doctor.bat --report`
* **Sync Visual Editor Bundle:** `node scripts/sync-visual-editor.cjs`
* **Run Host Unit Tests:** `cd drawio-desktop && npm test`
* **Run Editor Unit Tests:** `node --test mermaid-visual-editor/lib/fileio.test.ts mermaid-visual-editor/lib/serializer.test.ts mermaid-visual-editor/lib/store.test.ts`

## 2. CLI & Verification Script Guide

| Command | Purpose | Key Notes |
| :--- | :--- | :--- |
| `node scripts/sync-visual-editor.cjs` | Build Next.js visual editor & atomically swap bundle | Preserves absolute `/_next/` URLs |
| `node scripts/check-upstream.cjs` | Inspect upstream draw.io / visual-editor deltas | Uses `--no-tags` remotes |
| `node scripts/verify-ipc-integration.mjs drawio-desktop` | Real Electron CDP end-to-end test | Strips `ELECTRON_RUN_AS_NODE` + temp profile |
| `node scripts/verify-packaged-exe.mjs <releasesPath>` | Regression check on built `.exe` | Verifies hydration & Hub dialogs |
| `python scripts/validate-repo.py` | Validate UTF-8 no-BOM, JSON & doc anchors | Shared Agents Framework gate |

## 3. Targeted Test & Smoke Matrix

| Feature / Area | Targeted Unit or Integration Test | 1-Line Smoke Check |
| :--- | :--- | :--- |
| IPC validators & syntax auto-fixer | `cd drawio-desktop && npm test` | `node --check drawio-desktop/src/main/electron.js` |
| React Flow parser/serializer/store | `node --test mermaid-visual-editor/lib/fileio.test.ts mermaid-visual-editor/lib/serializer.test.ts mermaid-visual-editor/lib/store.test.ts` | `.\doctor.bat --smoke` |
| Electron CDP integration | `node scripts/verify-ipc-integration.mjs drawio-desktop` | `python scripts/validate-repo.py` |

## 4. Diagnostics & State Locations
* **Diagnostic Report:** `.\doctor.bat --report` writes `%USERPROFILE%\Downloads\Mermaid Manager - Diagnostic Report.md`.
* **Blessed Folder Store:** `%APPDATA%\draw.io\config.json` (must remain **UTF-8 without BOM**).

## 5. Common Failures & Exact Fixes

| Symptom / Error | Likely Cause | Exact Fix |
| :--- | :--- | :--- |
| Folder access says `path not authorised` | `%APPDATA%\draw.io\config.json` has UTF-8 BOM | Re-save `config.json` with UTF-8 without BOM (`UTF8Encoding($false)`) |
| 2-Way Visual Editor renders dead buttons | `out/` hand-copied or `/_next/` rewritten | Rebuild & deploy strictly via `node scripts/sync-visual-editor.cjs` |
| Verifier hangs waiting for CDP target | `ELECTRON_RUN_AS_NODE` leaked into Electron spawn | Ensure `delete env.ELECTRON_RUN_AS_NODE` before spawning Electron |
| `prompt() is not supported` dialog error | Native `window.prompt()` called in Electron renderer | Replace with `inAppDialog` / `appPrompt` / `appConfirm` |
