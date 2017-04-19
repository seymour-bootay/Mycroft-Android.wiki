# Overview
This document lays out the enhancements I plan on adding to Mycroft-Android in 2017.  They are listed in the order I plan on working on them. Please let me know if there are any other feature requests and I will see if I can work them in.  I welcome all feedback the good, the bad, and the ugly.  Please remember I do this in my free time, so I may not always be available but I do my best to respond in the Slack channel as soon as possible.  

### Features/Enhancements
* **“Conversation Mode”**
  * make the cards in the ui look like speech bubbles. The "mycroft says:" will be removed from the speech 
    bubble and the bubble will originate from a mycroft avatar on the left side. I will also have the speech 
    captured by the phone displayed in speech bubbles originating from the user's avatar, which will be on the 
    right side.  The idea is to make it look like a messaging app. The user will be able to upload and set their 
    avatar.
  * This feature will require adding a data layer for storing history.
* **Push notifications from Mycroft**
    * Stored in database and showed in UI like text message (extension of “Conversation Mode” above)
      * Option to speak when message received
        * Setting to allow this when phone set to vibrate
        * Need always running service to process messages when the app is not open.
* **Wear Settings Screen**
    * Always ambient mode setting (power saving)
    * More settings to come…
* **Mycroft Wear Watch Face**
    * watch face that will have mycroft logo that when tapped will kick off the speech recognizer.
* **Beacon functionality**
    * Ability to have phone/wear act as bluetooth beacon
    * Ability for the phone to detect beacons
    * Corresponding settings in phone/wear app
* **Connected To Mycroft Indicator**
    * setting to display an indicator on the main screen of the android app to show if the app is able to 
      connect to the specified mycroft-core endpoint.
* **Wifi Only Mode**
    * If this setting is enabled the phone app will only try to query mycroft if on wifi
      * Add another setting to map a specific mycroft endpoint (ip) to a specific wifi network (ssid)
      * Ability to specify an external mycroft endpoint to use when on cellular or unmapped network.  
        * This will require you to have a public mycroft  instance available.  There may be security concerns 
          with this proceed with caution.  (i.e. you may have to use wss and setup firewall rules.  My personal 
          preference would be to encrypt the payload as well as using transport security, that may come down the 
          road :)
* **TTS voice setting**
    * change the voice the phone app uses to speak.
* **Themes**
    * I am a sucker for dark themes, I want to add the ability for a user to be able to choose between light and 
      dark themes.


