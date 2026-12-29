# apkpos

Public release distribution repository for **nzBlazor** POS Android APK and version tracking.

## Files
- `version-enc.json`: Public metadata read by the nzBlazor app to detect newer versions. Holds the filtered short changelog (points from the last 48 hours; newest release points carry `<b>[Baru]</b>`) plus machine fields (`versionCode`, `commit`, `publishedAt`, `sha256`, `size`).
- `CHANGELOG.md`: Full cumulative changelog history, newest release section first. The publish script prepends each release here, then filters the 48h window into `version-enc.json`.
- `com.neobiz.nzblazor-Signed.apk` / `nzblazor-update.enc`: Latest published binaries (excluded from Git tree via `.gitignore` to prevent repository bloat; encrypted `.enc` asset is hosted on GitHub Releases).

## Automated Publishing
Run from the root `nzBlazor` project directory:
```powershell
pwsh scripts/publish_apk.ps1 -Changelog "Rincian catatan rilis"
```
This automatically compiles the Release APK, encrypts it to `nzblazor-update.enc` (AES-256-CBC), updates `version-enc.json` and `CHANGELOG.md`, commits and pushes to Git, creates the GitHub Release with the corresponding tag, and uploads the release asset.
