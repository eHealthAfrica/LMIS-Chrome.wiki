Step 1. While in the CCA project root directory. 
    run `cca plugin add plugin-name` plugin-name can be any of Cordova or Phonegap plugin examples: >` cca plugin add org.apache.cordova.core.vibration` or `cca plugin add https://git-wip-us.apache.org/repos/asf/cordova-plugin-dialogs.git`
  for more plugin check cordova or phonegap plugin repos, 

Step 2: update PROJECT_FOLDER/config.xml to add the plugin to your project.
example > <preference name="Notification" value="org.apache.cordova.Notification" />

use phonegap or cordova doc for the plugin to set it up properly.

Step 3: run `cca prepare` to update res/xml/config.xml and AndroidManifest.xml

Step 4: run your app.