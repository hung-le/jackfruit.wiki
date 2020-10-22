# Welcome to the jackfruit wiki!

jackfruit is an SSL client of the [Virtual Studio Raspberry Pi](https://jacktrip.zendesk.com/hc/en-us/articles/360055205313-Virtual-Studio-Image-for-Raspberry-Pi).

I am a parent volunteer for my children youth choir [Cantabile](https://cantabile.org/). Currently Cantabile is beta testing the excellent low-latency audio device from [Jacktrip Foundation](https://jacktrip.org/). As part of my interaction with our singers to help them with technical issue, there are occasion when I need to ask them to check on the status of the Raspberry Pi box (for example: checking a ping value from the box to the local gateway ...). I've found that asking our singers to

* install an SSL client, 
* then login, 
* then type various UNIX commands was a tall task and error prone. 

This tool is my attempt to make that task simpler. The tool comes with a pre-made set of commands, singer just need

* to install, 
* select a command from a list, 
* and run command.

![image-001.png](https://github.com/hung-le/jackfruit/blob/main/wiki/resources/image-001.png)

## Download

* Download from the [Releases](https://github.com/hung-le/jackfruit/releases) page. Currently only Mac version is available. PC and UNIX version will be available soon (just a matter of packaging them).
    * You might need to expand the "Assets" bullet point to see the list of files.
    * The mac version is the file ends with .pkg (for example: jackfruit-1.0.pkg)

## Install

* For Mac: you will likely get a warning when you tries to open the *.pkg file. This is due to the fact the *.pkg file is not signed by Apple. To get around that
    * Control-click file *.pkg
    * Choose "Open"
    * You should see an option to "Open" in the dialog
    * By default, jackfruit will be installed in the /Applications folder



