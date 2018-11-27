## Create app identifier in apple developer account portal

1. Goto this link https://developer.apple.com/account/ios/identifier/bundle to create App Identifier(Bundle Id)
2. Click the `+` button on the top right corner.
3. Enter the app name in `App ID Description`.
4. Enter the `Bundle Id`(Unique identifier for the app in reverse domain name notation eg. `in.testpress.appname`) under `Explicit App Id`.
5. Click `Continue` -> `Register`.

## Create the app in App Store

1. Goto http://appstoreconnect.apple.com
2. Click `My Apps` & click `+` button on top left corner -> `New App`.
3. Select `iOS` under `Platforms` & Enter app name at `Name` field & Select `Primary Language` as English
4. Select `Bundle Id` from the drop-down which you have created from the developer account portal
5. Enter the `SKU` same as bundle id(eg. `in.testpress.appname`).
6. Select `Limited Access` & Click `Create`.

## Changes needed to build an app for a new institute
1. Checkout new branch from master(`git checkout -b newInstituteName`)

2. Click project on the left pane & select `General` tab & Modify the `Display Name`(app name) & `Bundle Identifier`(Unique identifier for app in reverse domain name notation).
<img width="750" src="https://user-images.githubusercontent.com/13272208/48996976-25f34380-f174-11e8-9efe-676aa0725d66.png">

3. Go to `Constants.swift`(To search file `Ctrl + shift + o`).

4. Update `BASE_URL`(eg. `https://subdomain.testpress.in`), `APP_APPLE_ID` (Get from App Store -> App Info -> General Info -> Apple Id), `APP_SHARE_MESSAGE`.

5. Optionally update `TROPHIES_ENABLED`, `BOOKMARKS_ENABLED` fields if needed.

5. Go to `Colors.swift` & Update `PRIMARY` color.

7. Go to `MainMenuTabViewController.swift` & Update the tab items to be hidden.

``` swift
viewControllers?.remove(at: 4) // Discussion Forum
viewControllers?.remove(at: 0) // Activity Feed
```

8. Go to `Info.plist` & Enter the app display name in `Bundle name`(CFBundleName).

Note: `Bundle name` & `Bundle display name` needs to be the same.

9. If you want to hide the social login layout/sign up button goto `LoginViewController.swift` & update the below lines.

``` swift
signUpLayout.isHidden = true
// some other code
socialLoginLayout.isHidden = true
```

10. Replace [custom images for institute](https://github.com/testpress/ios-app/wiki/Custom-images-for-institutes).

Check this diff for further clarification https://github.com/testpress/ios-app/compare/ariseacademy

## Additional changes needed for white labeled institutes

1. Update the `Team` under `Signing` if needs to change the developer name.

2. Update the facebook app id in `FacebookAppID` key and `URL Schemes` under `URL types` on `Info.plist`

Check this diff for further clarification https://github.com/testpress/ios-app/compare/mathiit
