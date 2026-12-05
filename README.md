# ජෝතිෂ කේන්ද්‍රය (Android APK)

උපන් දිනය, වෙලාව, ස්ථානය අනුව නිරයන (වෛදික) ජන්ම කේන්ද්‍රය, පංචාංගය, විංශෝත්තරී දශා, යෝග, අෂ්ටකවර්ග, ෂඩ්බල, පොරොන්දම්, පලාපල, ගෝචර සහ සුබ අසුබ වේලාවන් ගණනය කරන Android යෙදුම.
සියලු ගණනය ෆෝන් එකේම සිදු වේ. අන්තර්ජාලය අවශ්‍ය නැත, ඔබේ දත්ත කිසිතැනකට යවන්නේ නැත.

මෙම ෆෝල්ඩරයේ ඇත්තේ වෙබ් යෙදුම (`www/index.html`) සහ එය APK එකක් බවට පත් කරන GitHub Actions workflow දෙකකි. `android/` ෆෝල්ඩරය workflow එක විසින්ම සාදයි.

## APK එක ලබා ගන්නේ කෙසේද

1. GitHub හි අලුත් repository එකක් සාදන්න (උදා: `jothisha-kendraya`).
2. මෙම ෆෝල්ඩරයේ සියලු ගොනු (සැඟවුණු `.github` ෆෝල්ඩරය ඇතුළුව) එයට upload කරන්න, නැත්නම් `git push` කරන්න. branch නම `main` විය යුතුය.
3. GitHub හි **Actions** tab එකට ගොස් **Build APK (debug)** ධාවනය වන තෙක් බලන්න. නැත්නම් එය තෝරා **Run workflow** ඔබන්න.
4. අවසන් වූ පසු run එක ඇතුළත **Artifacts** කොටසේ `jothisha-kendraya-debug-apk` බාගන්න. zip එක විවෘත කළ විට `app-debug.apk` ලැබේ.
5. APK එක ෆෝන් එකට යවා ඉන්ස්ටෝල් කරන්න. ෆෝන් එක “unknown sources” ඉන්ස්ටෝල් කිරීමට අවසර ඉල්ලුවොත් එම ගොනුව සඳහා පමණක් අවසර දෙන්න.

debug APK එක ඔබේම ෆෝන් එකේ භාවිතයට සහ මිතුරන්ට දීමට ප්‍රමාණවත්ය. Google Play එකට දැමීමට නම් පහත signed release ක්‍රමය භාවිතා කරන්න.

## Google Play සඳහා signed release (APK + AAB)

එක් වරක් keystore ගොනුවක් සාදන්න (එය සුරක්ෂිතව තබා ගන්න, නැති වුවහොත් යාවත්කාලීන කළ නොහැක):

```bash
keytool -genkeypair -v -keystore release.keystore -alias jothisha -keyalg RSA -keysize 2048 -validity 10000
base64 -w 0 release.keystore > keystore.b64      # macOS: base64 -i release.keystore -o keystore.b64
```

GitHub repository එකේ **Settings → Secrets and variables → Actions** හි secrets 4ක් එක් කරන්න:

| Secret | අගය |
|---|---|
| `KEYSTORE_BASE64` | `keystore.b64` ගොනුවේ සම්පූර්ණ අන්තර්ගතය |
| `KEYSTORE_PASSWORD` | keystore මුරපදය |
| `KEY_ALIAS` | `jothisha` (ඔබ දුන් alias එක) |
| `KEY_PASSWORD` | key මුරපදය |

ඉන්පසු **Actions → Build signed release (APK + AAB) → Run workflow**. අවසානයේ `jothisha-kendraya-release` artifact එකේ `app-release.apk` සහ `app-release.aab` ලැබේ. Play Console එකට upload කළ යුත්තේ `.aab` ගොනුවයි. `keystore` ගොනුව repository එකට commit නොකරන්න (`.gitignore` එක එය වළක්වයි).

## යෙදුම වෙනස් කරන්නේ කෙසේද

සියලු තිර `www/index.html` ගොනුවේ ඇත. එය සංස්කරණය කර commit කළ විට workflow එක නැවත ධාවනය වී අලුත් APK එකක් සාදයි. සෑම build එකකම `versionCode` එක workflow run අංකය අනුව ස්වයංක්‍රීයව වැඩි වේ.

- යෙදුමේ නම සහ package නම: `capacitor.config.json` (`appName`, `appId`). Play Store එකට දැමීමට පෙර `appId` එක ඔබේම අගයකට වෙනස් කරන්න (උදා: `com.yourname.jothisha`).
- යෙදුමේ අයිකනය: `icons/` ෆෝල්ඩරයේ PNG ගොනු (mipmap-mdpi සිට xxxhdpi දක්වා).

## දන්නා සීමා

- **හොඳම ප්‍රතිඵල සඳහා** සිංහල අකුරු ඇති Android 8 හෝ ඊට ඉහළ ෆෝන් එකක් භාවිතා කරන්න. මෙම යෙදුම Google Fonts භාවිතා කරන නමුත් අන්තර්ජාලය නැති විට ෆෝන් එකේ සිංහල අකුරු භාවිතා කරයි.
- ගණනය කළ ග්‍රහ පිහිටීම් Swiss Ephemeris වැනි වෙනත් මෘදුකාංගයක් සමඟ සංසන්දනය කර නැත. රවි, චන්ද්‍ර දෝෂය අංශක 0.01 ට අඩුය. අනෙක් ග්‍රහයින්ගේ දෝෂය සාමාන්‍යයෙන් අංශක 0.05 ට අඩුය. විස්තර යෙදුමේ “තවත් → නිරවද්‍යතාව” කොටසේ ඇත.
- පලාපල, තාරා බල, චන්ද්‍ර බල, පොරොන්දම් සහ සුබ අසුබ වේලාවන් සම්ප්‍රදායික රීති මත පදනම් වූ විස්තරයකි. විද්‍යාත්මකව සනාථ වී නැති බැවින් වෛද්‍ය, නීති, මූල්‍ය හෝ වෘත්තීය තීරණවලට පදනම් කර නොගන්න.
- මෙම workflow ඉදිරිපත් කිරීමට පෙර GitHub Actions හි ධාවනය කර පරීක්ෂා කර නැත. පළමු build එක අසාර්ථක වුවහොත් Actions run එකේ log එකේ දෝෂ පණිවිඩය බලන්න.
