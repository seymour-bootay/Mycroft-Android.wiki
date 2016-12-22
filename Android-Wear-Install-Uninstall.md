These instructions are no longer needed, the wear app is now bundled in the mobile app.
To install/uninstall the wear apk on your android wear device you will need a tool calld Android Device Bridge – commonly refered to as the adb.  This tool is bundled in the android sdk, you can download either the complete Android Studio ide or just the command line tools for various platforms here:  
[https://developer.android.com/studio/index.html.](https://developer.android.com/studio/index.html.)
Ensure that your phone and your watch are paired and connected in the Google Android Wear application.  If you have not done so you will need to enable Debugging on both the watch and the phone.  To do this you will need to invoke some developer vodoo to enable the developer options on both devices.  To summon the developer optons on the phone go to Settings/About Device (Settings/About on watch) tap the Build number seven times. This will add the developer options in the settings menu. In the developer options on your phone enable USB debugging and  connect your phone to your pc via a usb cable.  On the watch go to the developer optionsenable ADB debugging and Debug over bluetooth.  Open the Google Android Wear application on your phone.  It should indicate that you are connected to your watch. Click on the gear icon near the top to open the settings. Under the Debugging over bluetooth section select your watch as the device to debug and enable debugging over bluetooth.
The adb program will be located in the platform-tools directory of the android sdk.  You will need to use the following commands to either install or uninstall the apk on your smartwatch. (This document assumes you have already installed the mobile apk on your phone).    

<u>Install:</u>  
+ adb forward tcp:4444 localabstract:/adb-hub   
+ adb connect localhost:4444   
+ adb -s localhost:4444 install <i>path to.apk file</i>   
    <i>where path to.apk file</i> is the location of the wear .apk file   
    
<u>Uninstall:</u>  
+ adb forward tcp:4444 localabstract:/adb-hub    
+ adb connect localhost:4444    
+ adb -s localhost:4444 uninstall mycroft.ai  