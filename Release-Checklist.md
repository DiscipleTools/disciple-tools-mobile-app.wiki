### Pre-Release

1. - [ ] Check-in latest Language files from POEditor (https://poeditor.com/projects/view?id=303023) to `development`
1. - [ ] Create `release` branch from `development`
1. - [ ] (in `development`) [Bump version & versionCode](#XX)
1. - [ ] Confirm deployment of `release` branch to Expo: https://expo.io/@discipletools/discipletoolsapp?release-channel=release
1. - [ ] Launch D.T app from Expo `release` channel and perform [Regression Tests](#XX) for Android & iOS
1. - [ ] (if necessary) Bugfixes, and merge bugfixes back into `development`
1. - [ ] Updated screenshots (for various languages)
1. - [ ] Prepare Release Notes (and @ Thank Yous), and catalog: https://docs.google.com/spreadsheets/d/1oXBnp0iRhQ-1acafR2l-bEf8XQ9UqIwMSYvEkVzUQU0/edit?usp=sharing

### Release

1. - [ ] [Play Store Admin Panel Instructions](#XX)
1. - [ ] [App Store Management Panel Instructions](#XX)
1. - [ ] Expo builds for Android & iOS (instructions?)
1. - [ ] Publish/upload build binaries, Keywords!, Release Notes, and Screenshots (for each language)
1. - [ ] [GitHub Release Instructions](#XX)

### Post-Play/App Store Approval

1. - [ ] Delete `release` branch
1. - [ ] Update Expo, and any packages (`ncu -u`) (instructions?)

### Refs

- https://developer.android.com/distribute/best-practices/launch/localization-checklist
- https://github.com/OWASP/owasp-mstg
- https://www.taraspan.com/blog/mobile-application-testing-checklist/
- https://buildfire.com/app-store-optimization-checklist/
