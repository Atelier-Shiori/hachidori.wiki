# Why make Hachidori if HAPU exists?
HAPU is not open source software and for the fact that it crashed when I tried launching it on my Macbook Pro shows that an alternative needs to be made. Since my work on MAL Updater OS X is functional (It detects the titles correctly most of the time), I decided to port it over to Hummingbird and it took only a few hours.

Hachidori will also add some advanced features like hotkeys and ignore lists (via directories and regular expressions).

# Why Open Source instead of Closed Source?
While people say closed source is secure because you can't see the source code, it's not necessarily the case since it's basically security via obscurity (practicing good security practices and performing code audits are more effective). Also, Closed Source does no good for a new Anime tracking site like Hummingbird as people can't learn how to make their own applications. 

Open sourcing Hachidori allows people how to use the API for Hummingbird and other sites so that they can make their own applications. In addition, it provides an opportunity for the community to fix bugs or improve the program.

# What Players and Streaming Sites does Hachidori Support?
Mplayer, MPV, VLC, Quicktime Player. Streaming Sites like Crunchyroll and Daisuki is currently supported and more is on the way, hopefully. English versions of the site is only supported.

# Will you add MyAnimeList syncing?
Not yet, but it's coming soon. However, if you want a program to update your MyAnimeList automatically, use [MAL Updater OS X](http://malclientdev.chikorita157.com), which I also created.

# The program isn't working. No matter how many times I play a file, it won't detect anything?
Note that you need to activate the scrobbler first or perform a ondemand update before Hachidori can detect what you are watching and then update the list. I decided to have it manual so that it won't impact the energy usage of your computer and turn it on when you need it. If you don't want to set this manually, you can enable the "Start Scrobbling at Startup" option to have Hachidori start it when it launches.

# Why Hachidori detects the title incorrectly sometimes?
It's the drawback of automatic detection since the program needs to search in order to get the ID associated with the detected title. Simply put, there is no silver bullet since various fansub groups title the videos slightly differently. Beta 1 improves on the recognition of titles and episodes, adds correction/exception list feature and now checks for alternate titles (if enabled).

# Can I release a modified copy of Hachidori?
Sure, as long you keep the copyrights in tact. However, you must share the source code to comply with any classes that uses GPL as you must provide the source code. Otherwise, you must remove the associated libraries if you don't want to share the modified program.

# Can you add X feature to Hachidori?
Just ask in the [official forum post](https://forums.hummingbird.me/t/hachidori-open-source-hummingbird-scrobbler-for-os-x/16952) on Hummingbird.me and I will think about it. The program will be updated regularly (few updates per month or so).