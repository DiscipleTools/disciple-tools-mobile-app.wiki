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
1. - [ ] [Expo builds](https://docs.expo.io/distribution/building-standalone-apps/) for Android & iOS 
    - `expo build:android --release-channel production`
    - `expo build:ios --release-channel production`
1. - [ ] [Play Store Admin Panel Instructions](#XX)
    - Release Dashboard -> Manage Release -> ...
1. - [ ] [App Store Management Panel Instructions](#XX)
1. - [ ] Publish/upload build binaries, Keywords!, Release Notes, and Screenshots (for each language)
1. - [ ] [GitHub Release Instructions](#XX)

### Post-Release

1. - [ ] Delete `release` branch (and switch back to `development` branch)
1. - [ ] Bump version & versionCode (inside `app.json`)
1. - [ ] [Update Expo](https://docs.expo.io/workflow/upgrading-expo-sdk-walkthrough/) `expo upgrade`
1. - [ ] Update any packages `ncu -u` (instructions?)

### Refs

- https://developer.android.com/distribute/best-practices/launch/localization-checklist
- https://github.com/OWASP/owasp-mstg
- https://www.taraspan.com/blog/mobile-application-testing-checklist/
- https://buildfire.com/app-store-optimization-checklist/
