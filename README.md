# Color Play – Android app

A toddler coloring app: brushes, fill patterns, 44 pictures, guided tracing and a color-match game.
Works fully offline once installed. Colorings are saved on the phone.

## Build the APK for free on GitHub (no installs needed)
1. Sign in at github.com and create a new repository (any name, can be Private).
2. On the new repo page, click "uploading an existing file" and drag in everything
   from this folder (the `app` and `gradle` folders and the loose files).
3. Click "Commit changes".
4. Add the build recipe: open the **Actions** tab, click "set up a workflow yourself",
   paste the contents of `.github/workflows/build-apk.yml`, and click "Commit changes".
   (Skip this if the `.github` folder already uploaded.)
5. In the **Actions** tab, open the running "Build Color Play APK" job and wait about 3–5 minutes
   for the green check mark.
6. Scroll down to **Artifacts**, download **ColorPlay-apk**, and unzip it to get `app-debug.apk`.

## Build with Android Studio instead
Open this folder in Android Studio, let it sync, then choose
**Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## Install on the phone
Copy `app-debug.apk` to the phone (Google Drive, email or USB), tap it, and allow
"Install unknown apps" for the app you opened it with when Android asks.
Android may warn that the app is from an unknown developer; that is expected for apps
you build yourself.
