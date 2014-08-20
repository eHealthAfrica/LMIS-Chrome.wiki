Build LoMIS for android using the [chrome apps for mobile toolchain](https://github.com/MobileChromeApps/mobile-chrome-apps/blob/master/docs/Installation.md)

Once that's set up you need to install plugins:

Step 1. While in the CCA project root directory.
    run `cca plugin add plugin-name` plugin-name can be any of Cordova or Phonegap plugin examples:

    cca plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-vibration.git
    cca plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-dialogs.git
    cca plugin add https://github.com/vliesaputra/DeviceInformationPlugin
    cca plugin add https://github.com/aharris88/phonegap-sms-plugin.git
    cca plugin add https://github.com/katzer/cordova-plugin-local-notifications.git
    cca plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-camera.git
    cca plugin add https://github.com/phonegap-build/BarcodeScanner.git
    cca plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-geolocation.git
    cca plugin add https://github.com/whiteoctober/cordova-plugin-app-version.git
    
    Note(exclude plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-geolocation.git if you are using cca v0.3.0 and above)


Step 2: run `cca prepare` to update res/xml/config.xml and AndroidManifest.xml permissions.

Step 3: see https://github.com/MobileChromeApps/mobile-chrome-apps/blob/master/docs/Publish.md#publish-to-the-play-store for publishing guide.
