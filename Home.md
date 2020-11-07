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

* Download from the [Releases](https://github.com/hung-le/jackfruit/releases) page.
    * You might need to expand the "Assets" bullet point to see the list of files.
    * The mac version is the file ends with .pkg
    * The PC version is the file ends with *.msi
    * The Linux version is the file ends with *.rpm
    * If you already have Java installed, you can just download the *.jar version.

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
* For Linux: install using the *.rpm file. To start, run /opt/jackfruit/bin/jackfruit

## Usage

On starting, jackfruit will try to auto-login to your jacktrip device using jacktrip.local. If that fail, a login dialog will be presented where you can set the correct value for the hostname/ip.

Once connected (check the status on the bottom right), you can select from a list of commands and run them.

## Common use case

### Get IP address and MAC address

* Command: 'Network - Get interface info'. This command will print out the device network interface info.

### Get sound card info

* Command: 'Sound - List Devices'. This command will list the playback device(s)

### Check headphones

* Command: 'Sound - Headphones Test (local)'. This command will play sound for left ear and right ear (3 times). The sound is generated locally so no network/server is involved. Useful to verify that the headphones is working correctly.

### Check microphone 

* Command: 'Sound - Test microphone'. This command will record a 10 second clip. This recording is done locally so no network/server is involved. Useful to verify that the microphone is working correctly.

### Check playing back

* Command: 'Sound - Test playback'. This command will play back the audio recording made by previous step to verify that the recording was done correctly.

### Get gateway info

* Command: 'Network - Get routing info'. This command will print out the routing information which includes the local gateway. You can use the gateway IP for the next command.

### Check ping value to local gateway

* Command: 'Network - Ping gateway'. This command will ping the local gateway. You can use this to verify that your network cable is performing correctly.

### Check to see if your firewall allow TCP connection to port 4464

* Command: 'Network - Check TCP port 4464'. This command will attempt to make a outbound TCP connection to the loopback test server. You can use this to see if your firewall is allowing (or blocking) outbound connection to port 4464. Note that the IP address provided might be stale/invalid.

## See also

Technical support docs for Cantabile choir

* jackfruit [help page](https://jacktrip.zendesk.com/hc/en-us/articles/360056952934-jackfruit-an-SSH-client-for-the-Virtual-Studio-Raspberry-Pi) at Jacktrip
* My collection of notes for [Jacktrip](https://bitbucket.org/hle999-team/jacktrip-doc/wiki/Home)
* My collection of notes for [Jamulus](https://bitbucket.org/hle999hle/jamulus-doc/wiki/Home)
