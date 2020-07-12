### Pre-Release

1. - [ ] Check-in latest Language files from POEditor (https://poeditor.com/projects/view?id=303023) to `development`
1. - [ ] Create `release` branch from `development`
1. - [ ] Confirm deployment of `release` branch to Expo: https://expo.io/@discipletools/discipletoolsapp?release-channel=release
1. - [ ] Launch D.T app from Expo `release` channel and perform [Regression Tests](#XX) for Android & iOS
1. - [ ] (if necessary) Bugfixes, and merge bugfixes back into `development`
1. - [ ] Updated screenshots (for various languages)
1. - [ ] Prepare Release Notes (and @ Thank Yous), and catalog: https://docs.google.com/spreadsheets/d/1oXBnp0iRhQ-1acafR2l-bEf8XQ9UqIwMSYvEkVzUQU0/edit?usp=sharing

### Release

1. - [ ] Merge into `master` branch (and confirm CI/CD GitHub Action success)

#### Android

1. - [ ] ~~[Expo build](https://docs.expo.io/distribution/building-standalone-apps/) for Android~~ (auto-triggered upon merge to `main` branch)
    - ~~`expo build:android --type app-bundle --release-channel production --non-interactive`~~
1. - [ ] (optional) Test Android APK/AAB via Android Studio device emulator:
    - Launch Android Studio
    - Import APK/AAB
    - Run on simulator
1. - [ ] (optional) Test Android APK/AAB on-device ("sideload"):
    - Login to Expo.io from Android device
    - Download "Build artifact": https://expo.io/dashboard/discipletools/builds/
    - Manually install (ensure "Settings -> Security -> Unknown sources" is enabled)
1. - [ ] Play Store instructions:
    - Release Dashboard -> Manage Releases -> Create New Release
    - Upload APK/AAB build binaries
    - Specify Keywords, Release Notes, Screenshots (for each language) (copy from previous and modify)
    - Submit

#### iOS

1. - [ ] ~~[Expo build](https://docs.expo.io/distribution/building-standalone-apps/) for iOS~~ (auto-triggered upon merge to `main` branch)
    - ~~`expo build:ios --release-channel production --non-interactive`~~
1. - [ ] App Store instructions:
    - https://appstoreconnect.apple.com
    - My Apps -> D.T -> (+) VERSION OF PLATFORM
    - Specify Keywords, Release Notes, Screenshots (for each language)
1. - [ ] (optional) Test iOS IPA via XCode device emulator:
    - TODO: instructions... via Repo and Expo locally only?
1. - [ ] Upload iOS IPA binary:
    - From MacOS, launch `Transporter` App, and select IPA
    - Wait for the Build to upload and then process on App Store Connect
    - (+) Build on "Prepare for Submission" form to link newly processed build
    - "Submit for Review"
    - Prompt: "Your app is using the Advertising Identifier (IDFA). You must either provide details about the IDFA usage or remove it from the app and submit your binary again."
        - Answer 'Yes' to Export Encryption (bc of HTTP/S), and then answer 'No'
        - Answer 'Yes' to IDFA (bc of Facebook/Expo), and then check 2nd and 3rd options, and check "I, understand"
    - "Waiting for Review"

### Post-Release

1. - [ ] Delete `release` branch (and switch back to `development` branch)
1. - [ ] Bump version & versionCode (inside `app.json`)
1. - [ ] [Update Expo](https://docs.expo.io/workflow/upgrading-expo-sdk-walkthrough/) `expo upgrade`
1. - [ ] ~~Update any packages `ncu -u` (instructions?)~~ (`expo upgrade` will update packages to support version of Expo, and this will often update to too recent of packages which are not compatible with Expo; yet sometimes it's necessary)
1. - [ ] Perform GitHub Release on `master` branch

### Refs

- https://developer.android.com/distribute/best-practices/launch/localization-checklist
- https://github.com/OWASP/owasp-mstg
- https://www.taraspan.com/blog/mobile-application-testing-checklist/
- https://buildfire.com/app-store-optimization-checklist/
