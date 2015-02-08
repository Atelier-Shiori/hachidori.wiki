Hachidori is an Open Source Hummingbird.me Scrobbler for OS X.

This project is [no way associated](https://forums.hummingbird.me/t/hachidori-my-hummingbird-me-app/1775) with a vaporware Hummingbird Client by the same name.

FAQ and Change log can be seen at the [official website](http://hachidori.ateliershiori.moe).

# Features as of 1.0 Final
* Automatic and Ondemand Scrobbling of currently playing Anime

* Crunchyroll, Daisuki, AnimeLab, Anime News Network and Viz Support (more coming soon) when Safari, Webkit or Chrome is used

* Mplayer, mpv, SPlayerX, VLC and Quicktime Support

* Share Services Support (Twitter, Facebook, Messages, etc) for sharing your thoughts on a show you just updated to social networks

* Scrobble History

* Status Updating of last updated show (show status, episode, rating, privacy setting and notes can be edited) 

* Basic Show Information on the show the Scrobbler last updated

* Customizable Global Hotkeys (Confirm Update, Toggle Automatic Scrobbling, On Demand Scrobbling, Show Status Window)

* Privacy Support 

* Search Cache - Caches found anime ids with detected video titles

* Update Correction and Detection Exception List (for titles that are troublesome to detect or recognized incorrectly) - Exception list is exportable and importable in JSON format

* Uses Open Sourced Anitomy C++ library ([confirmed working on OS X](https://github.com/chikorita157/Anitomy-Objc-Wrapper-demo) with minor modifications) for accurate title and episode detection.

* Ignore Directories with videos you don't want Hachidori to detect

* Ignore filenames with Regular Expressions support

* Unit Tests for testing for the correct AniID with a set dataset

# Next Major Release (1.1 - Released February 7, 2015)
* Auto Exceptions
* Ability to set Episode Offsets and Thresholds for Anime Exceptions
* Ability to find unrecognized titles and add them to the exceptions
* Kodi and Movist support
* Netflix and Plex Media Server detection
* Stream detection under Omniweb and Roccat
* Recognition improvements
* Improvements in the source code

# Near future (1.1.2 - Mid March)
* Plex Theater Support via RPC JSON APIs
* Ability to define players manually
* Offline Support
* More Code Refractoring

# Future Release (1.2 or beyond)
* Bookmarket Support to update streaming Anime from browsers not supported by Apple Scripting Bridge (Firefox, Opera)
* Localization Support
* Possibly add option to share thoughts to the Hummingbird feed (if API is added).