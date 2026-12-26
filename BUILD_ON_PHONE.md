# Build ALI CRAFT 3D APK on Your Android Phone (No PC Needed)

1. Extract `ALI_CRAFT_3D_Android_Project.zip` on your phone using **Files** or **ZArchiver**.
2. Open **Google Chrome** on your Android phone and go to **https://github.com** (sign in or create a free account).
3. Tap **+** → **New repository**, name it `ali-craft-3d`, and tap **Create repository**.
4. Tap **uploading an existing file**, upload the extracted project files/folders (keeping `.github/workflows/build-apk.yml` intact), and tap **Commit changes**.
5. Open the **Actions** tab in your repository. GitHub automatically downloads Three.js r128 into `app/src/main/assets/three.min.js`, compiles the Android app (`com.alicraft.game`), and builds `ALI_CRAFT_3D.apk` in about 2 minutes.
6. Tap the completed workflow run → scroll to **Artifacts** → tap **ALI_CRAFT_3D_APK** to download the zip containing `ALI_CRAFT_3D.apk`.
7. Extract `ALI_CRAFT_3D.apk` and tap it to install on your Samsung/Android phone (allow **Install unknown apps** when prompted).
