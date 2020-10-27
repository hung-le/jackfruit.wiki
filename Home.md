# Welcome to the jackfruit wiki!

jackfruit is an SSH client for the [Virtual Studio Raspberry Pi](https://jacktrip.zendesk.com/hc/en-us/articles/360055205313-Virtual-Studio-Image-for-Raspberry-Pi).

I am a parent volunteer for my children youth choir [Cantabile](https://cantabile.org/). Currently Cantabile is beta testing the excellent low-latency audio device from [Jacktrip Foundation](https://jacktrip.org/). As part of my interaction with our singers to help them with technical issues, there are occasions when I need to ask them to check on the status of the Raspberry Pi box (for example: checking a ping value from the box to the local gateway ...). I've found that asking our singers to

* install an SSH client, 
* then login, 
* then type various UNIX commands was a tall task and error prone. 

This tool is my attempt to make that task simpler. You can think if jackfruit as a diagnostic tool that let you query your jacktrip device for information. The tool comes with a pre-made set of commands, you just need

* to install, 
* select a command from a list, 
* and run command.

![image-001.png](https://github.com/hung-le/jackfruit/blob/main/wiki/resources/image-001.png)

## Download

* Download from the [Releases](https://github.com/hung-le/jackfruit/releases) page. Currently Mac and PC versions are available. UNIX version will be available soon (just a matter of packaging them).
    * You might need to expand the "Assets" bullet point to see the list of files.
    * The mac version is the file ends with .pkg
    * The PC version is the file ends with *.msi

## Install

* For Mac: you will likely get a warning when you try to open the *.pkg file. This is due to the fact the *.pkg file is not signed by Apple. To get around that
    * Control-click file *.pkg
    * Choose "Open"
    * You should see an option to "Open" in the dialog
    * By default, jackfruit will be installed in the /Applications folder
* For PC: you will likely get warning  when you try to open the *.msi file. This is due to the fact the *.msi file is not signed by Microsoft. 
    * When you receive the warning message, don’t click on the ‘Don’t run’ option.
    * Instead, click on the More info link, displayed beneath the warning message.
    * Now, a new prompt will be displayed.
    * Click on Run anyway.
    * After the installer is completed, click on the "jackfruit" icon on your desktop to start.

## Usage

On starting, jackfruit will try to auto-login to your jacktrip device using jacktrip.local. If that fail, a login dialog will be presented where you can set the correct value for the hostname/ip.

Once connected (check the status on the bottom right), you can select from a list of commands and run them.

## Commands

* Log - jacktrip: get log entries for jacktrip process
    * Useful to check to see if there are any error on starting/stopping jacktrip
* Log - jamulus: get log entries for jamulus process
    * Useful to check to see if there are any error on starting/stopping jamulus
* Log - jack: get log entries for jack process
    * Useful to check to see if there are any error on starting/stopping jack
* Log - jacktrip-agent: get log entries for jacktrip-agent process
    * jacktrip-agent is the component that communicates with app.jacktrip.org
* Log - jacktrip-patches: : get log entries for jacktrip-patches process
    * jacktrip-patches is the component that patches up the running images if there is an update
* Sound - Get Volumes: show current volumes
* Sound - List Devices: list sound devices
* Sound - List PCMs: list PCM's
* Network - Get interface info
* Network - Get routing info
    * The output of this will the input for the next command (ping gateway)
* Network - Ping gateway: specific to user network. User might need to adjust value of gateway IP (from above output)
* Network - Ping loopback test server: the default value might need to be adjusted
    * The loopback test server IP could change so my default value might no longer valid
* Process - Get process info (jack only): list process limited to matching "jack"
* Process - Get process info (all): list all processes

## See also

Technical support docs for Cantabile choir

* My collection of notes for [Jacktrip](https://bitbucket.org/hle999-team/jacktrip-doc/wiki/Home)
* My collection of notes for [Jamulus](https://bitbucket.org/hle999hle/jamulus-doc/wiki/Home)
