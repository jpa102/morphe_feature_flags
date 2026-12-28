# my app keeps crashing after enabling specific flags, what should i do?

the easiest way is to clear the app's data

# i want it to stop crashing without clearing the app data, any other method(s)?

let's use youtube as an example here, so here's the activity manager method:

- download activity manager: https://github.com/ActivityLauncher/ActivityLauncher (either there or from google play store with ads)
- open activity manager
    - find your patched youtube build
    - search for `com.google.android.apps.youtube.app.application.Shell$SettingsActivity`
    - press "Launch activity"
- go to feature flags manager as usual and remove any potential problematic flags, which you can document its behavior by crash logs or similar

another method by storage access framework:

- download apktool m: https://maximoff.su/apktool/
- open apktool m
    - select your original youtube apk
    - press "Embed documents provider"
    - patch the apk (the one ending with `_dp`) into morphe manager or any patch manager and update it
- don't open the newly patched app yet, force stop it and clear the cache (not the data)
- go to the "Files" app (usually `com.google.android.documentsui`)
    - if it can't be launched normally or isn't present in the app list, install this app: https://play.google.com/store/apps/details?id=com.marc.files
- after getting in the "Files" app, open the sidebar and look for your patched app (usually the app name followed by the package name)
- navigate to `data > shared_prefs` *(location may be different)* and open the file named `morphe_prefs.xml` using [Total Commander](https://www.ghisler.com/androidapp.htm)'s text editor (Totalcmd-Editor)
- find `_feature_flags` in search and delete one of the flags (if you have a lot of flags force enabled or disabled and don't know which one is causing the problem, it's better to delete the `<string name="` tag altogether)
- save the file after editing
- try opening the app and see if it doesn't crash anymore
    
