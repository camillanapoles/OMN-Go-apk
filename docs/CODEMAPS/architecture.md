# OMN-Go-apk — System Architecture

<!-- codemap: refreshed 2026-11-19 · base ab06531 · scan: manual -->

## Type
Single app: Go HTTP server + plain-JS embedded frontend, wrapped by an Android
WebView app (gomobile AAR). Also builds desktop binaries (linux/windows).

## Layers (top → bottom)
```
 Android (android/app, java, no AndroidX)          Desktop (main_desktop.go)
   MainActivity ─ ServerService ── starts ─┐       main_desktop → backend
   WebViewSetup (WebView UI)               │
   ShareIn/ShareOut · IntentBridge         ▼
   Shortcuts · Fullscreen · ExportProvider   backend.StartServer
                                             backend/ (facade, 6 funcs)
                                                      │
                                     backend/internal/app (package app)
                                       server.go · routes · *_app.go
   browser ──HTTP 127.0.0.1:<port>──────────────┤
                                                ├── render   (md→html, templates)
                                                ├── storage  (file layout)
                                                ├── config   (settings store)
                                                ├── db       (SQLite+backups)
                                                ├── gitsync  (git pull/push)
                                                ├── search   (index)
                                                ├── files    (Files page)
                                                ├── exchange (note import/export)
                                                ├── status   (Status page)
                                                └── logx     (log hub → SSE)
```

## Data flow
note `.md` → noteheader.Parse → goldmark render → html cache on disk →
WebView/browser. Writes go through /api/save → storage. Sync = gitsync over
SSH, LAN sharing off by default (binds 127.0.0.1).

## GitOps CI/CD (fork layer, refreshed 2026-11-19)
```
upstream/master ──ff──► origin/master (mirror; test.yml gates it, Dockerfile)
arena/<id> (sessão)     : PR → Fork CI = Quality Gate ∥ APK Build (o run do
                          PR é o único build da SHA; dedup só em push)
cnmfs/dev → merge/sync-cnmfs (staging): corrente automática dos PRs
merge/sync-cnmfs → main (production): Promote workflow, sem mão
main + Release (manual) : spec gate → tag v<ver>-f.N → Build OMN-Go →
                          GitHub Release (7 assets)
fork-sync.yml (weekly)  : upstream ff → PR (PAT FORK_SYNC_TOKEN)
GitOps Guard            : política de branch de origem em cada PR; rulesets
                          via governance.yml; Cleanup varre arena/* pós-merge
Protection              : rulesets em staging e production, GitOps Guard
                          obrigatório
```

## Key entry points
- main_desktop.go (`//go:build !android`)
- backend/backend.go (StartServer, WaitUntilReady, ServerPort…)
- backend/internal/app/server.go (registerRoutes)
- android/app/src/.../ServerService.java (Android lifecycle)
