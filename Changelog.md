# 1.0 Beta 2 (November 25th, 2014)
## New Features
* Share options are now accessible from the main Hachidori status item Menu 

## Fixes and Enhancements
* Last updated title and episode is moved to the main status item menu
* Fixed Episode correction
* Change the API URLs to use the official Hummingbird API URLs instead of Mashape
* Fixed issue where alternate title tagline will show when a title does not have any

# 1.0 Beta 1 (November 24th, 2014)
## New Features
* Anime Exceptions List and ability to correct incorrectly detected Anime Titles. Anime exception lists are exportable/importable
* Ignore Directories and Filenames. File Name Ignore list can use Regular Expressions supported by [Oniguruma](http://www.geocities.jp/kosako3/oniguruma/doc/RE.txt)
* Detection Engine uses open source [Anitomy Parser Library](https://github.com/erengy/anitomy) by default to parse title and episode from video file
* You can correct episode number using the update status feature (Do not use it when auto scrobbling is turned on)
* Yosemite UI Features (Vibrancy and new unified titlebar) are supported and can be disabled
* Additional information (alternate title, rating, finished airing date) about the updated title is now shown in the status window.
* Stream Detection now supports Webkit
* New toolbar icons

## Fixes and Enhancements
* Dialog will show instead of a notification when user opens the program the first time to allow easy access to Preferences so that he/she can login.
* Season detection is now fixed
* Alternate title is now considered when finding the associated slug for a title and is enabled by default
* Fixed memory leak when performing an update
* Removed unnecessary languages and documents with associated frameworks (Sparkle and Ogrekit) resulting in smaller program size.
* Fixed the Hachidori status menu Icon when the menu is open
* Notification will no longer appear if Auto Scrobble at startup is enabled

# 1.0 Alpha 3 (November 13th, 2014)
##New Features

* SPlayer Support
* Search Cache (quickens the Scrobbling process by storing previously updated title IDs with detected titles, can be disabled)

## Improvements and Bug Fixes
* Fixed crash when the user have the menu open while the program is performing an update
* Quicktime Player support fixed
* If the title only has one word, it’s considered as the title id
* Season is properly recognized by the program
* Recognition Engine improvement and fixes
* Interface fixes and additional checks added before a user can log off.

# 1.0 Alpha 2 (October 30th, 2014)

## New Features:
* Stream Support for Crunchyroll and Daisuki (Safari and Chrome only)
* Last Scrobbled Title viewable from Hachidori Menu. Also, Edit Status is accessible from the menu.
* Hummingbird Specific Support with Ratings, Status, Notes and Privacy Support
* Setting to set newly scrobbled titles with private privacy setting
* On-Demand Scrobbling Global Hotkey (cmd+shift+U)
* Recognition Engine Fixes
* Reduced Program Size (Now, the program takes 4.7 MB instead of 6 MB)

# 1.0 Alpha 1 (October 24th, 2014)
* Initial Release