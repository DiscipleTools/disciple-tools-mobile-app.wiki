## Release Checklist

### Pre-Release

1. - [ ] Check-in latest Language files from POEditor (https://poeditor.com/projects/view?id=303023) to `development`
1. - [ ] Create `release` branch from `development`
1. - [ ] Confirm deployment of `release` branch to Expo
1. - [ ] [Regression Tests](#XX) for Android & iOS
1. - [ ] Updated screenshots (for various languages)
1. - [ ] Prepare Release Notes (and @ Thank Yous), and catalog: https://docs.google.com/spreadsheets/d/1oXBnp0iRhQ-1acafR2l-bEf8XQ9UqIwMSYvEkVzUQU0/edit?usp=sharing

### Release

1. - [ ] [Play Store Admin Panel](#XX)
1. - [ ] [App Store Management Panel](#XX)
1. - [ ] Expo builds for Android & iOS (instructions?)
1. - [ ] Publish/upload build binaries, Release Notes, and Screenshots (for each language)

### Post-Release

1. - [ ] (if necessary) Merge any bugfixes from `release` into `development`
1. - [ ] [GitHub Release](#XX)
1. - [ ] Delete `release` branch
1. - [ ] Bump version & versionCode (instructions?)
1. - [ ] (if applicable) Update Expo, and any packages (`ncu -u`) (instructions?)
