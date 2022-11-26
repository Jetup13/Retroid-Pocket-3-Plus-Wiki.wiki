WORK-IN-PROGRESS

Welcome to the Retroid Pocket 3 Plus Wiki

Please check the pages on the right hand side (bottom of page if on mobile).

# First Time Setup

* This setup guide will not link to any *illegal* roms, warez, or BIOS websites.

Requirements|Notes
:-----------|:----
Retroid Pocket 3 Plus|[goretroid](https://www.goretroid.com/collections/frontpage/products/retroid-pocket-3-handheld-retro-gaming-system-1)
RetroArch|[Download](https://buildbot.libretro.com/stable/1.13.0/android/RetroArch.apk)
Daijishou|[Download](https://github.com/magneticchen/Daijishou/releases)

### Setup Wizard

When you first boot up your device you will be greeted with a setup wizard. Do the following:

* Enable Google Play Services (This will enable the Google Play store)
* I'd recommend not installing the preinstall apps. They are outdated.
* Select AOSP Launcher for now

<details>
<summary>Setup Wizard Dropdown</summary>
<br>

Steps|
:----|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/setup1.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/setup2.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/setup3.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/setup4.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/setup5.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/setup6.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/setup7.png)|

</details>

### Prepare Folders

We will be using the internal storage of the Retroid Pocket 3 Plus:

* Download these [folders](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/raw/main/Files/RP3Plus.zip)
* Place the extracted folder into the internal storage of your device
* It should look like: `roms\systemname`

### Installing Apps

We will now go through installing apps:

* To install apks: Open the `Files` app > Locate & open the apk > Insatll
* Install the latest stable [RetroArch](https://buildbot.libretro.com/stable/1.13.0/android/RetroArch.apk) apk.
* Install the latest [Daijishou](https://github.com/magneticchen/Daijishou/releases) apk

#### Manual RetroArch Setup

<details>
<summary>Manual Setup</summary>

* Open RetroArch > Select Online Updater > Update the following
* Update Core Info Files
* Update Assets
* Update Controller Profiles
* Update GLSL Shaders

Next Setup Port 1 Controls

* `Input` > `Port 1 Controls` > Configure every button you can > `Save Controller Profile`

Next Configure RetroArch

* _Anything with a ✓ is up to the user_

|RetroArch > Settings >|Change|User Preference|Note|
|:---------------------|:-----|:--------------|:---|
|`Input`|Maximum Users > 1|✓|Leave to 5 if you plan on using multiple controllers
||[Heptic Feedback/Vibration > Enable Device Vibration (For Supported Cores) > On](https://github.com/Jetup13/Retroid-Pocket-2-Plus-Wiki/wiki/RetroArch#vibration)|
||Menu Controls > All Users Control Menu > On|
||
||
|`On-Screen Display`|On-Screen Notifications > Notification Visibility > "Load Content" Startup Notification > Off|✓|
||On-Screen Notifications > Notification Visibility > Input (Autoconfig) Connection Notifications > Off|✓|
||On-Screen Notifications > Notification Visibility > Cheat Code Notifications > Off|✓|
||On-Screen Notifications > Notification Visibility > Input Remap Loaded Notifications > Off|✓|
||On-Screen Notifications > Notification Visibility > Config Override Loaded Notifications > Off|✓|
||On-Screen Overlay > Display Overlay > Off|✓|If you plan on using a overlay then use [this](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Files/RP3Overlay.zip) instead|
||
||
|`User Interface`|Show Advanced Settings > On|✓|Back out of menu for it to take effect
||Quit on Close Content > CLI|✓|Useful for launchers|
||Menu Item Visibility > Show Help > Off|✓|
||Menu Item Visibility > Show Explore > Off|✓|
||Menu Item Visibility > Show Images > Off|✓|
||Menu Item Visibility > Show Music > Off|✓|
||Menu Item Visibility > Show Netplay > Off|✓|
||Menu Item Visibility > Show History > Off|✓|
||Menu Item Visibility > Style of Date and Time > HH:MM (AM/PM)|✓|
||Menu Item Visibility > Quick Menu > Show Start Recording > Off|✓|
||Menu Item Visibility > Quick Menu > Show Start Streaming > Off|✓|
||Menu Item Visibility > Quick Menu > Show Latency > Off|✓|
||Menu Item Visibility > Quick Menu > Show Video Layout > Off|✓|
||Menu Item Visibility > Settings > Show Frame Throttle > Off|✓|
||Menu Item Visibility > Settings > Show Recording > Off|✓|
||Menu Item Visibility > Settings > Show Accessibility > Off|✓|
||Menu Item Visibility > Settings > Show Power Management > Off|✓|
||Menu Item Visibility > Settings > Show Network > Off|✓|
||Menu Item Visibility > Settings > Show User > Off|✓|
||Menu > xmb|✓|Save Configuration and restart RetroArch for it to take effect|✓|
||Appearance > Menu Scale Factor > 0.90x|✓|
||Appearance > Menu Layout > Handheld|✓|
||
||
|`Directory`|File Browser > Select the location of your roms|✓|

Next Setup Hotkeys

* _Anything with a ✓ is up to the user_

Navigate to RetroArch > Settings > Input > Hotkeys

|Setting|Button|User Preference|Notes|
|:------|:-----|:--------------|:----|
|Hotkey Enable|L3||Always set this option when using Hotkeys|
|Load State|L1|✓|
|Save State|R1|✓|
|Reset Game|L2|✓|
|Quit RetroArch|R2|✓|
|Menu (Toggle)|X|✓|

<br>
</details>

### Download Cores

* Open RetroArch > `Main Menu` > `Online Updater` > `Core Downloader` > Download the cores you want

### BIOS folder

* You will need to acquire BIOS by yourself. 
* Place your RetroArch BIOS in the default RetroArch BIOS folder: `RetroArch\system`
* You can find a list of systems that require bios [here](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/Emulators-and-Formats#emulator-list)

### Roms folder

* You will need to acquire roms by yourself. 
* Place your roms inside the `rom\systemname` folder
* You can find a list of each systems file extension [here](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/Emulators-and-Formats#emulator-list)

### Daijishou Setup

* Open Daijishou > Select `Download` > Select the platforms you want to add > Ok
* Highlight Platform > Select `Paths` > Locate the platforms folder > Ok > `Sync`
* Double Check it's loading RetroArch by clicking 🖊️ icon > Scroll down to `Player Settings` > Make sure the default player drop-down has `RetroArch` selected