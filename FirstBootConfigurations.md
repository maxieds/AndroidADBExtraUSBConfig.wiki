# AndroidADBExtraUSBConfig Wiki!

This project is intended to provide much needed help with the ADB device configurations of some obscure and often misbehaved Android devices like my 2015 model-year-era **_DROID TURBO 2_** (which prior to my exhaustive efforts tonight on _12/30/2017_ has just plain _never_ "worked" on Linux or Windows for application debugging). There is always the option of [ADB debugging over WiFi](https://developer.android.com/studio/command-line/adb.html#wireless), but this seems to be non-native to me and beyond what users of phones and/or devices whose manufacturers prefer to avoid deviant behavior should expect to configure standard application debugging on their test platforms. As it turns out, in most instances this workaround is unnecessary provided the desperate would be Google searcher (formerly yours truly) is willing to get their hands a little dirty with undocumented UDEV and Windows driver configurations. Fortunately, I have done most of the dirty work to get my antique misbehaving phone working with USB as an ADB device using stock tools. On Windows 10, my work around is a modification of the default [Google USB driver](https://developer.android.com/studio/run/win-usb.html) that ships as a fairly standard extra with **_Android Studio_**. It always makes me nervous to install someone else's so-termed "**universal ADB device driver**" (i.e., see [here]() and [](here), for example) in place of standard tools developed by high profile organizations -- especially in my case if they still don't manage to get the device configured out-of-their-box in only one minimal step. 

# History and project motivation 

I added a post to resolve those Google searchers with my phone who are still likely to find out-of-date information on fixing the ADB device properties on their now aging (READ: even less likely to be fixed by Motorola these days) phones and devices on **XDA Forum**. This post is now linked at [this page](). If you have literally tried **everything** practical and exhausted the knowledge-base offered you by Google for your device, it appears you have just gotten lucky and stumbled onto the right page and into the expertise of this Android 
hacker / "tweaker"'s findings after having purchased (seemingly, mind you) ___The World's Most Preeminently Badly Behaved and Misconfigured From PCB Android Device for Android Development Newbies___ (TM). By this I mean that when I bought the device from the local Verizon store at the time, it was top-of-the-line and recommended to me by the sales person as a good phone for Android application development with it's high processing capability for that generation of phones. 

Now (nearly two years later) I finally found an application (see [here](https://bitbucket.org/maxieds/nfccardemulator) for the NFC BuzzCard emulator stub listed as an intentionally private repo on BitBucket) that prompted me to actually need a necessarily functional working ADB configuration for this phone. As it turns out NFC device emulation via HCE is now almost standard in recent Android SDK revisions, and is not terribly difficult to get working correctly to communicate with the ubiquitous 13*kHz range (non-HID) door readers implemented in most building interfaces in your local large semi-urban campus sprawl on the US Atlantic coast. This makes tinkering with the default-issue DESFire EV1 devices provided to you as a student as a part of registration on campus a particularly fun hobby -- if only my antique two-year-old Motorola phone could be used for development with the stock tools **Android Studio** has to offer (and there are many). NOW THE MOTOROLA DROID TURBO 2 HAS A WORKING ADB DEVICE PROFILE WITH A PREDICTABLE (NO FEELING LUCK MAYBE DRIVER INSTALLS HERE) INSTALLATION ON LINUX AND WINDOWS 10! I do not use, or readily have access to a Mac OS X box for testing and development. My feeling is that the "**real**" Android developers will be using Linux or Windows anyways -- especially as a Mac (FreeBSD though it may have once been, and still possessing a working terminal) is really just a pretty GUI wrapper for "no I'm not really using Windows" (anymore) style developers who for one reason or another never learned how to use Linux proper anyways (__personal opinion__). The UDEV configurations in this repo should transfer however, but of course have not been tested or verified. :1234: 

### Short rant on the out-of-the-box quality of Motorola series DROID* phones: 

For the record, 
I also **DO NOT** like or appreciate the OEM / Motorola drivers and software currently available for download as support for the phone on Windows 10. For one, they do not provide an effective functional ADB configuration after the install. And secondly, Motorola just tacks on administrative overhead with their buggy profile and checks for "upgrades". To be honest, as relatively straightforward as it was for me to get the device configured correctly on modern Linux and Windows 10 instals within a few hours of **actually trying** (READ: modifying the search string in my Google queries from DROID TURBO 2 to generic UDEV settings) to find a reasonable hacking solution to the problem, I'm honestly taken aback and more recently **annoyed** at the fact that the manufacturer shipped this device without at least satisfactory OEM software to configure it! In short, this page demonstrates how to fix broken ADB device setups misconfigured not through user error, but instead by the deviant nature of their device, and moreover, suggests to me that one ought reconsider the **_Samsung XXX_** or other top-of-generation series of phones when considering my next new Android device purchase. I have had better luck with these devices in the past. And with that, let's conclude my rant and get to the actual useful findings of the evening, shall we? 

# Getting the device configured on Debian* Linux

## Configuring UDEV for the device

This procedure should work on any recent Debian-derivative distribution running on top of the `apt` package manager such as Ubuntu, Mint, vanilla Debian, etc. 
Assuming the user you are running as already has UDEV / *plugdev* group permissions, which can be verified by running 
```
## List of groups the current user is a member of:
$ id -n -G | tr " " "," | xargs -n1 echo "User $(whoami)'s Groups: $1"
## Pretty-printed test for whether the user is in plugdev or not:
$ echo $(if $(id -a | grep -q plugdev); then echo "USER ~{$(whoami)}~ IS A PLUGDEV GROUP MEMBER!"; else echo "USER ~{$(whoami)}~ IS *NOT* A PLUGDEV USER (X)"; fi
```
we need only to setup the UDEV rules for live configuring the pluggable Android devices (i.e., your cell phone) for use with `adb`. (NOTE: If the user you intend to be running while debugging with **Android Studio** is not in the **plugdev** group, you can fix this by adding them to it using the following command: `sudo adduser username plugdev`.)

There are many references on the net for the contents of the stub file `/etc/udev/rules.d/51-android.rules` (which we need to create), and some of them are definitely better and/or more detailed than others. I personally like the continually updated (by means of user forks) rules file available for download at the [M0Rf30/android-udev-rules](https://github.com/M0Rf30/android-udev-rules) repo. My personal fork including the configuration for the **DROID TURBO 2** device at hand is available at [maxieds/android-udev-rules](https://github.com/maxieds/android-udev-rules), though at some point I would expect the admin of the main repo site to incorporate these changes into the main branch. If you have another USB devices that needs custom configuration, be sure to check the main branck of the [M0Rf30/android-udev-rules](https://github.com/M0Rf30/android-udev-rules) repo for the current Android UDEV device definitions. Additional files supplementing the basic data found in these two projects is easy to find online, for instance [here](https://github.com/snowdream/51-android/blob/master/51-android.rules), [here (shorter)](https://gist.github.com/Androguide/8445305) and [here for writing more general udev rulesets](http://www.reactivated.net/writing_udev_rules.html). 

Once you have copied the rules file into it's full path in `/etc`, you will need to execute the following to get the new device UDEV handlers working correctly (on most machines): 
```
# Update permissions on the file we just edited:
$ sudo chmod a+r /etc/udev/rules.d/51-android.rules
# Restart UDEV
$ sudo udevadm control --reload-rules
$ sudo service udev restart
# Restart the ADB server
$ adb kill-server
# Replug your Android device and verify that USB debugging is enabled in developer options
$ adb devices
# ... YOU SHOULD NOW SEE YOUR DEVICE IN THE ADB OUTPUT LIST ... 
```

### Still Troubleshooting? See the next suggestions. 

If for some reason your device still does not show up, make sure that you have **Settings > Developer options > USB Debugging** enabled **on the running** Android device. If this still does not work try the following suggestions: 

* Try running the command `export PATH=${PATH}:/home/maxie/android-sdk-linux_x86/platform-tools` and then
* From the **Settings** app on your phone, navigate to **Settings > Developer options > Debugging > Revoke USB debugging authorizations** and reset this (this action will force the device to respond to new incoming/outgoing requests from the PC interface by having the user agree to accept connections from the fingerprinted PC USB device). 
* Make sure that the correct file transfer mode is set by selecting **Settings > Developer options > Networking > Select USB Configuration [=MTP (Media Transfer Protocol)]** (try setting the option to **Charging** first and then reselecting the **MTP** option); 
* Check the local PC USB device configuration by running the following:
```
## Should see an entry for "Motorola" (or whatever you corresponding device manufacturer is)
$ lsusb
## This will give the "raw" data reported when the USB device is registered with the system:
$ dmesg | grep -A 3 -B 10 -E "New USB device found"
## Depending on what lsusb returned:
$ ls -l /dev/bus/usb/001/* && find /dev -iname '*android*'
```

# Exporting UDEV to Windows 10 drivers (a.k.a., the port WINE to Windows suggestion): 

As a variant of the the old Unix joke goes in obscure 20-year-old Slashdot references: _How do we propose that we go about fixing Windows?_ ... **Well, I propose we port WINE to Windows** ...  With this in mind and in this spirit, let's port the oh-so-wonderful Linux UDEV config for use with the Google USB driver extra package Windows. Despite my earlier opinionation on the "girly" comforts of the Mac OS X UI, I am practically not a technology snob and I do understand that many developers are for one reason or another tethered to Windows box either by choice or circumstances beyond their control -- like the application and supporting software **only** work when run from Windows. My first forays into Android application development (as it turns out in unlikely twist of circumstance and fate) started on a loaner Windows 10 Enterprise machine. Strangely though it may seem now, I did manage to get lucky enough with one (some that I can no longer remember, nor reproduce) driver install to end up with a working ADB configuration that recognized my **DROID TURBO 2** device within Android Studio. The development of my custom experimental NFC card emulation application went off with out a hitch until I installed new Atmel USB drivers for use with the wonderfully enlightening [Chameleon Mini card cloner and NFC debugger device](https://github.com/emsec/ChameleonMini/wiki), which then took over the initial USB settings and turned my ADB connection with the existing phone to dust. Enter the fruits of this project to the rescue. 

## The format of the new custom USB UDEV device specs for Android phones:
The typical basic format of en entry in the (new) UDEV rules file conforms to the spec 
```
SUBSYSTEMS==”usb”, ATTRS{idVendor}==”xxxx″, ATTRS{idProduct}==”xxxx″, MODE=”066X″
```
though more devices attributes can be set (following for example, from the standard `dmesg | tail -n 25` output printed when the device is attached over USB). I needed an extended set of configuration options in the form of (all on a single line)
```
# udev rule to detect Motorola (DROID TURBO 2) 
# [a.k.a. the "infamous" phone that never works on Linux or Windows 10]
SUBSYSTEM=="usb", ATTR{idVendor}=="22b8", ATTR{idProduct}=="2ea4", ENV{adb_user}="yes", ENV{adb_adbfast}="yes", MODE="0660" GROUP="plugdev", SYMLINK+="android%n"
```
where the ATTR{idVendor/idProduct} settings for the custom device are snarfed from the following `lsusb` command output 
```
$ export LSUSBOUT=$(lsusb | grep -i "Motorola" | sed -e 's/^.*ID //' | sed 's/ .*//') && echo ATTR{idVendor}==\"$(echo ${LSUSBOUT} | cut -d ':' -s -f 1)\", ATTR{idProduct}==\"$(echo ${LSUSBOUT} | cut -d ':' -s -f 2)\"
```
These extra settings are sufficient to get the **DROID TURBO 2** recognized, so we will move on from here. 

## Plan of attack

Since the Google USB drivers are an easy to obtain and reputable replacement for the OEM drivers available for download in one form or another, from some place or another, online, and since I **had** a working ADB setup using these devices, we plan to use these drivers as the base of our custom Windows setup and **selectively tweak** (or, say, inform the stock code what to do with our notably "deviant" Android devices by giving the device manager hints on the parameters to set in the plugged device's USB config). Along the way, I will modify some of the configuration strings for the stock Google USB driver to indicate upon successful install that we are using our newly modded USB device setups in the Windows 10 **Device Manager** display. On the surface of it, things are good with respect to this approach since the Google USB extra (add-on package available with the Android SDK manager) provides us with some nice human-readable files for guidance. In particular, and most notably, we have 

