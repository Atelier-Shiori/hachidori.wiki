You have downloaded Hachidori and you don't know what to do. Here are some simple steps to get it working.

# 1. Set your User name and Password
You should see a notification stating that you should save your account information first. To do this, click the Hummingbird icon on the Menu bar, Click Preferences and then click Login. Then type your Hachidori Username and Password and then click Save Login.
![](http://skitch.chikorita157.com/howtologin.jpg)

Note: Passwords are not stored by the program since tokens are used. Do not share this token with other people. 

# 2. Start the Scrobbler or Perform a Manual Update
To do this, click on the Hummingbird Icon icon and then click "Start Scrobbling." The program will start checking for playing files every 5 minutes and if a video file is playing, it will do its magic. Once updated, if the same video file is playing or an earlier episode, it will not update the list.

If you want to just update your list now while watching a show, just click the "Update Now" menu option or press CMD+Shift+U.

Hint: You can have scrobbling start automatically by enabling the "Start Scrobbling at Startup" option in General Preferences.

Players and Streaming Sites supported by Hachidori are MPlayer (Mplayer OS X Extended, Mplayer, MplayerX), mpv, VLC, Quicktime Player, Crunchyroll and Daisuki. Streaming detection only works in Safari and Google Chrome.

# Other Things
Once the program detects a title, you can edit the status such as watch status, rating, notes and privacy settings for that title by clicking the Edit Status button (or the icon with a piece of paper and a pencil) or clicking the Hachidori Menu Icon > Last Scrobbled Title > Update Status. Also, you can view the history of what Anime the program scrobbled in the past by clicking the stopwatch icon or "View History" toolbar icon. 

Also, you can share your thoughts to various social networks by clicking the "Share" button.

## Other Preferences Options
Set Newly Scrobbled Titles to Private - This will apply the private privacy setting by default. Privacy settings can be updated with Edit Status feature.

## Advanced Options (Alpha 4 or later)
Note that you need to relaunch Hachidori for these options to apply.

### OS X Yosemite Only
**Disable Yosemite Style Title Bar**
This will revert the title bar back to the style in OS X 10.9 and earlier.
`defaults write moe.ateliershiori.hachidori DisableYosemiteTitleBar -bool true`

To reenable:
`defaults write moe.ateliershiori.hachidori DisableYosemiteTitleBar -bool false`

**Disable Vibrancy**
By default, vibrance effect is set, but it can be disabled.
`defaults write moe.ateliershiori.hachidori DisableYosemiteVibrance -bool true`

To reenable vibrancy:
`defaults write moe.ateliershiori.hachidori DisableYosemiteVibrance -bool false`

# License
Hachidori is licensed under the New BSD License. You may make modifications to the program or release your own versions as long the copyright remains in tact on the About Screen and the Source Code

Copyright © 2009-2014, Atelier Shiori.
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met: 

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer. 

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution. 

3. Neither the name of the Atelier Shiori nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.


THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.