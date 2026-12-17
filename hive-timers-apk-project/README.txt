BUILD THE APK ON GITHUB (free account, nothing to install)
1. Unzip this folder.
2. On github.com create a new repository.
3. Upload everything, keeping the folders. The .github folder is hidden on some
   devices: if it is missing, use "Add file > Create new file", name it
   .github/workflows/apk.yml and paste in the contents of that file.
4. Open the Actions tab > Build APK and wait for the green check
   (or press "Run workflow").
5. Open the finished run, download "hive-timers-apk", unzip it,
   and install app-debug.apk. Allow installs and notifications when asked.
