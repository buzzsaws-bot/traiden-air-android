TRAIDEN Air Android APK project

This project wraps the existing TRAIDEN Air HTML interface in an Android WebView.
It is a UI demo only: it will not control the mini-split until the IR bridge and command protocol are configured.

Build APK automatically using GitHub Actions:
1. Create a GitHub repository and upload ALL files in this folder to its root.
2. On GitHub, open Actions tab. If prompted, enable Actions.
3. Select "Build TRAIDEN Air APK" and press Run workflow (or let the push workflow run).
4. Wait for the workflow to finish successfully.
5. In the workflow run, scroll to Artifacts and download traiden-air-debug-apk.
6. Extract the ZIP; app-debug.apk is inside.
7. Transfer APK to Android phone, tap it, allow installation from that source if prompted, and install.

You can also build locally in Android Studio by opening this project folder and running the app or Build > Build APK.
