# Cloud Release Pipeline (`release-pipeline.md`)
> Visual companion to `Cloud Release Version Bump` — the color-coded path from a push on `master` to two published release artifacts.

## 1. Where This Fits
The header, one-line summary, links, walkthrough and code anchors for this flow live in `docs/ARCHITECTURE.md` under `Cloud Release Version Bump`. This page only carries the diagram and the surrounding version rules so the main architecture document stays readable.

## 2. Release Flow

```mermaid
flowchart LR
    classDef startNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef processNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef outputNode fill:#15803d,stroke:#14532d,color:#ffffff
    classDef trapNode fill:#b91c1c,stroke:#7f1d1d,color:#ffffff

    PUSH([Push to master<br/>with app-code change]):::startNode -->|"triggers workflow"| VER[Work out the release version]:::processNode
    VER -->|"stamps package.json"| STAMP[Stamp version after sync]:::processNode
    STAMP -->|"builds both targets"| BUILD[electron-builder]:::processNode
    BUILD -->|"portable target"| PORT([...-Portable.exe]):::outputNode
    BUILD -->|"nsis target"| SETUP([...-Setup.exe]):::outputNode
    PORT -->|"uploads"| REL([GitHub Release<br/>creates tag vX.Y.Z]):::outputNode
    SETUP -->|"uploads"| REL
    VER -.->|"docs-only push"| SKIP[Workflow filtered out]:::trapNode

    subgraph Legend["Legend (Color Guide)"]
        L1([Blue = Trigger]):::startNode
        L2[Teal = Version and Build Steps]:::processNode
        L3([Green = Published Artifacts]):::outputNode
        L4[Red = Filtered Path]:::trapNode
    end
```

## 3. Plain-English Walkthrough
A push that touches app code starts the workflow. The first step asks Git for the newest `v*` tag, compares it with `drawio-desktop/drawio/VERSION`, and picks the next patch (or the upstream version when that is newer). That number is stamped into `package.json` after `sync.cjs` runs. electron-builder then produces both targets from one configuration file, and the release step publishes them under a tag that becomes the new source of truth.

## 4. Guardrails
* A docs-only push is filtered out and never builds — no wasted release.
* Pushing a `v*` tag yourself rebuilds exactly that version; `workflow_dispatch` accepts an explicit version.
* Upstream tags must never be fetched (see `Tag Versioning Collision`), because a foreign tag would be read as "newest".
* Never commit the built binaries; they are git-ignored.

## 5. Code Anchors
* `.github/workflows/build.yml :: build-portable`
* `drawio-desktop/electron-builder-win.json :: artifactName`
* `drawio-desktop/sync.cjs :: disableUpdate`
* `drawio-desktop/build/sign-trusted.mjs :: configuration`
