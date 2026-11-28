# APK Forge builds

This repository is managed by the **APK Forge** single-page builder.

Each build commits your web content to `www/`, then GitHub Actions scaffolds a native
Android WebView shell around it and compiles an APK. Content is served to the WebView
over `https://appassets.androidplatform.net/` so that CORS, storage and file pickers
behave exactly as they do in a browser.

- `www/index.html` — your app content (plus any extra assets)
- `.github/workflows/build-apk.yml` — the build pipeline
- Finished APKs appear under **Releases** and as workflow **Artifacts**

Nothing here needs to be edited by hand.
