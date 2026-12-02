# FTP-LIB (OTA Modules & Auto-Manifest)

Repository for hosting gaming root module release packages and auto-updating the online OTA JSON manifest (`ota/modules_manifest.json`) used by `com.ftp.gujjar`.

## OTA Manifest Endpoint
- **JSON Path:** `ota/modules_manifest.json`
- **Raw URL:** `https://raw.githubusercontent.com/Gujjar0012/FTP-LIB/main/ota/modules_manifest.json`

## Included Module Keys
- `integrity` — Integrity Box / Play Integrity setup
- `zygisk` — Zygisk / ZygiskNext setup
- `hma` — HMA OSS / Hide My Applist setup

## Release Asset Naming for Auto-Update
When publishing a new GitHub Release, attach `.zip` files matching these keywords so `.github/workflows/update-modules-json.yml` updates `version` and `url` automatically:
- Integrity module: include `integrity`, `pif`, or `playintegrity` in the `.zip` filename
- Zygisk module: include `zygisk` in the `.zip` filename
- HMA module: include `hma` or `applist` in the `.zip` filename
- 
