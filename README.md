# OneNote Tablet Releases

Non-root patched OneNote for Android tablets.

## What this patches

- Single-pane sidebar replaces the stock multi-column layout
- Floating draggable ink toolbar
- Color picker with hue/saturation pad and hex input
- Pen/highlighter presets, hold to reorder
- App bar hides while inking
- Rename, delete, reorder sidebar items
- Settings in the three-dot menu: fullscreen, blur, no keyboard on canvas, stylus-only, toolbar labels, sharper PDF printouts

## Install

Download the `.apks` from [Releases](https://github.com/youssefnoser/OneNote-tablet-releases/releases). Uninstall the Play Store version first (signing key differs).

1. SAI: open the .apks file. [Play Store](https://play.google.com/store/apps/details?id=com.mtv.sai)
2. Shizuku + SAI: uses Shizuku for the install session
3. adb: unzip, then:
   ```
   adb uninstall com.microsoft.office.onenote
   adb install-multiple base.apk split_config.ar.apk split_config.en.apk split_config.xxhdpi.apk
   ```

## Limitations

- Sign-in uses embedded WebView, no SSO with other Microsoft apps
- Intune-managed corporate accounts won't work
- Needs re-patching when Microsoft updates OneNote

## Base version

OneNote build `1807431211`
