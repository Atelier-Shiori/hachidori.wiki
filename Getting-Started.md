You have downloaded Hachidori and you don't know what to do. Here are some simple steps to get it working.

Need help, have a feature request or encounter a bug? Post it at the [Hachidori Topic on the Hummingbird Forums](https://forums.hummingbird.me/t/hachidori-open-source-hummingbird-scrobbler-for-os-x/16952) or create an issue [here](https://github.com/chikorita157/hachidori/issues).

# 1. Set your User name and Password
You should see a dialog message box stating that you need to login. To login for the first time, click Yes to show the Preferences window. It will take you to the Login pane for you to login. If you happen to dismiss the message box, click the Hummingbird icon on the Menu bar, Click Preferences and then click Login. Then type your Hachidori Username and Password and then click Login.
![](http://skitch.chikorita157.com/howtologin.jpg)

Note: Passwords are not stored by the program since tokens are used and they do expire. Do not share this token with other people. This token will be saved to the login Keychain in the future once this application is Gatekeeper signed.

# 2. Start the Scrobbler or Perform a Manual Update
To do this, click on the Hummingbird Icon icon and then click "Start Scrobbling." The program will start checking for playing files every 5 minutes and if a video file is playing, it will do its magic. Once updated, if the same video file is playing or an earlier episode, it will not update the list.

If you want to just update your list now while watching a show, just click the "Update Now" menu option or using the recorded hotkey for Ondemand Scrobbling.

Hint: You can have scrobbling start automatically at launch by enabling the "Start Scrobbling at Startup" option in General Preferences.

Players and Streaming Sites supported by Hachidori are
* Supported Players: MPlayer (Mplayer OS X Extended, Mplayer, MplayerX), mpv, Movist, VLC, Kodi and Quicktime Player
* Supported Streaming Sites: Crunchyroll, Daisuki, Anilab, Anime News Network, Viz, Netflix and Plex Media Server. 

Note that Streaming detection only works in Safari (including Webkit), Omniweb, Roccat and Google Chrome. Note that Netflix detection will only work in Safari, but sites that require HTML scraping won't be supported by Chrome.

# Other Things
Once the program detects a title, you can edit the status such as watch status, rating, notes, episode number and privacy settings for that title by clicking the Edit Status button (or the icon with a piece of paper and a pencil) or clicking the Hachidori Menu Icon > Update/Correct > Update Status. Also, you can view the history of what Anime the program scrobbled in the past by clicking the stopwatch icon or "View History" toolbar icon. 

Also, you can share your thoughts to various social networks by clicking the "Share" button or clicking on one of the social network options on the Hachidori Menu under the Share submenu.

## Other Preferences Options
![](http://hachidori.ateliershiori.moe/assets/General.png)
* Start Hachidori at startup - When you start your computer, Hachidori will automatically launch
* Confirm newly scrobbled titles or Confirm before updating title - This allows you to confirm the update before applying them to the library. You can confirm updates by clicking the notification, clicking the "Confirm Update" from the Hachidori menu or using a recorded Hotkey for it.
* Set Newly Scrobbled Titles to Private - This will apply the private privacy setting by default. Privacy settings can be updated with Edit Status feature.
* Monitor Rewatches - If enabled, Hachidori will automatically keep track of rewatching status (e.g. playing an earlier episode of a completed series). (1.1.5 or later)
* Enable Search Cache - Hachidori will store the detected title with the found title id to make scrobbling faster. If you have problems with incorrect titles being updated (which is unlikely), you can always clear the search cache.
* Enable Auto Exceptions - Read more about it on [this page](https://github.com/chikorita157/hachidori/wiki/About-Auto-Exceptions)

### UI Setting (OS X 10.10 or Later)
Modifying these settings require a relaunch.

* Disable Yosemite Style Title Bar - This will revert the title bar back to the style in OS X 10.9 and earlier.

* Disable Vibrancy - By default, vibrance effect is enabled, but you can disable it by enabling this option.'

## Login
* Reauthorize - If the program notifies that the user credentials expired, you can reauthorize your account by using this option. You need to input the password for the account you are currently logged into to generate a new token.

## Hotkeys
![](http://hachidori.ateliershiori.moe/assets/Hotkeys.png)

This preference pane allows you to customize global hotkeys for the following functions: Confirm Update, Scrobble Now, Show Status Window, Toggle Automatic Scrobbling. Key combinations with Shift+CMD+(Whatever key) (e.g. Shift+CMD+U) is recommended.

# License
Hachidori is licensed under the New BSD License. You may make modifications to the program or release your own versions as long the copyright remains in tact on the About Screen and the Source Code

Copyright © 2009-2015, Atelier Shiori.
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met: 

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer. 

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution. 

3. Neither the name of the Atelier Shiori nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.


THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.