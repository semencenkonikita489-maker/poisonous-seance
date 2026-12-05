# DEADLOCK Android wrapper

Android project scaffold on branch `deadlock-android`.

- Package: `ru.deadlock.healthillness`
- Minimum Android: API 23
- Offline local WebView entry: `app/src/main/assets/index.html`
- Build workflow: `.github/workflows/build-apk.yml`

IMPORTANT: the standalone game HTML asset is not yet committed. The existing root `index.html` in this repository is a different project and was not copied into the app. Add the correct game HTML as `app/src/main/assets/index.html`, then run the workflow from the Actions tab.
