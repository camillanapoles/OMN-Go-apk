# Dependencies & Integrations

<!-- codemap: refreshed 2026-11-19 · base ab06531 · scan: manual -->

## Go (go.mod, module net.basov.omngo, go 1.25; real build = Go 1.26)
- github.com/yuin/goldmark v1.8.2 (markdown; WithHardWraps, WithUnsafe)
- github.com/go-git/go-git/v5 v5.19.2 (sync; pull w/o checkout)
- modernc.org/sqlite v1.34.4 (pure-Go SQLite; CGO off)
- tool: golang.org/x/mobile (gomobile bind → android/app/libs/omngo.aar)
New deps need maintainer reason; go.sum built inside Docker (never committed).

## Android
minSdk 23 · target/compile API 34 · build-tools 34.0.0 · NDK 25.2.9519653 ·
Gradle 8.5 · AGP 8.2.2 · ZERO AndroidX/AppCompat (only fileTree libs/).
Flavors: standard (release) + fdroid (F-Droid server only). versionCode =
YY*100000+MM*1000+S (fdroid ×10 + abi offset).

## Frontend vendored (offline assets in html/)
KaTeX + auto-render · highlight.js · web fonts. Updated only via
local/initial/offline_asset_downloader.sh.

## CI/CD (GitHub Actions, public repo = free)
| Workflow | Trigger | Role |
|---|---|---|
| test.yml (upstream) | push/PR → master | gate: Dockerfile target test |
| fork-ci.yml (fork) | push + PR | Quality Gate ∥ APK Build (o run do PR é o único build da SHA) |
| fork-sync.yml (fork) | weekly + dispatch | upstream ff → PR omn-go/sync → staging (PAT FORK_SYNC_TOKEN) |
| promote.yml (fork) | push em cnmfs/dev e staging | arena/* → cnmfs/dev → staging → main, sem mão |
| gitops-guard.yml (fork) | cada PR | política de branch de origem dos rulesets |
| governance.yml (fork) | landing em cnmfs/dev, staging ou main | aplica os rulesets de doc/gitops/rulesets |
| cleanup-branches.yml (fork) | push em main | varre arena/* cujo trabalho chegou |
| release.yml (fork) | manual, -f issue | spec gate → tag v<ver>-f.N → build → Release (7 assets) |
| android-gomobile-release.yml (fork, "Build OMN-Go") | tag v* | APK assinado + desktop, GitHub Release |
| sync-gitlab.yml | disabled on fork | upstream GitLab mirror |
Build: Dockerfile (local e CI, um grafo; local/build.sh usa os mesmos stages).
Cache: type=gha scopes omngo/omngo-test, mode=max, export-only-on-dev
(10 GB pool self-eviction). Signing: repo secrets (fork keystore
~/keystores/omngo-fork outside repo); F-Droid re-signs with own key.

## External services
- GitHub: PR auto-merge, branch protection (main+dev), Actions cache, Releases.
- Git servers (user-configured) for app-level sync over SSH (gitsync).
- GitLab: none on fork (mirror disabled).

## Docs & metadata
doc/ (API.md, TERMINOLOGY, TESTING, decisions/) ·
metadata/net.basov.omngo.fdroid.yml · fastlane changelogs per versionCode.
