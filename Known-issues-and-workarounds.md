### When submitting to App Store you must select Advertising Identifier (IDFA) acknowledgements

> Your app is using the Advertising Identifier (IDFA). You must either provide details about the IDFA usage or remove it from the app and submit your binary again.

ref: https://github.com/expo/expo/issues/1138

ref: https://docs.expo.io/versions/latest/distribution/app-stores/#apple-will-ask-you-whether-your-app-uses-the-idfa-because-expo-depends-on-segment-analytics-the-answer-is-yes-and-youll-need-to-check-a-couple-boxes-on-the-apple-submission-form-see-segments-guide-for-which-specific-boxes-to-fill-in

ref: https://segment.com/docs/sources/mobile/ios/quickstart/#step-5-submitting-to-the-app-store

Even if you’re not currently doing mobile install attribution, if you get asked, “Does this app use the Advertising Identifier (IDFA)?” on this page, you’ll want to check the following three boxes:

1. “Attribute this app installation to a previously served advertisement”
1. “Attribute an action taken within this app to a previously served advertisement”
1. “I, YOUR_NAME, confirm that this app, and any third party…”

### iOS Picker does not display (white screen), or certain items do not display (in case of DatePicker with a max/min specification)

This an issue with iOS 13+ in Dark Mode.  Workaround is to switch to Light Mode (Settings -> Display & Brightness)

ref: https://github.com/GeekyAnts/NativeBase/issues/2966