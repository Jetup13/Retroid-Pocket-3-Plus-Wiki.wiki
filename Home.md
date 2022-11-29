WORK-IN-PROGRESS

Welcome to the Retroid Pocket 3 Plus Wiki

Please check the pages on the right hand side (bottom of page if on mobile).

<details>
<summary>Specs</summary>
<br>

Unit|Spec
:---|:---
Processor|`Unisoc Tiger T618`
CPU|`2*A75@2.0GHz + 6*A55@2.0GHz`
GPU|`Mali G52 MC2@850MHz`
DRAM|`4GB LPDDR4x@1866MHz（3733Mbps`
Storage|`128GB eMMC 5.1`
Touch screen|`4.7 inch, 750x1334@60fps, 450nits`
OS|`Android 11`
Interface|`720p Micro HDMI + 3.5mm Audio Jack + USB TypeC`
Battey|`4500mAh`

</details>

# First Time Setup

* This setup guide will not link to any *illegal* roms, warez, or BIOS websites.

Requirements|Notes
:-----------|:----
Retroid Pocket 3 Plus|[goretroid](https://www.goretroid.com/collections/frontpage/products/retroid-pocket-3-handheld-retro-gaming-system-1)
RetroArch|[Download](https://buildbot.libretro.com/stable/1.13.0/android/RetroArch.apk)
Daijishou|[Download](https://github.com/magneticchen/Daijishou/releases)

# 1. Setup Wizard

<details>
<summary>Setup Wizard Dropdown</summary>
<br>

When you first boot up your device you will be greeted with a setup wizard. Do the following:

* Enable Google Play Services (This will enable the Google Play store)
* I'd recommend not installing the preinstall apps. They are outdated.
* Select AOSP Launcher for now

<details>
<summary>Image Dropdown</summary>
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

</details>

# 2. Prepare Folders and Install Apps

<details>
<summary>Prepare Folders Dropdown</summary>
<br>

We will be using the internal storage of the Retroid Pocket 3 Plus:

* Download these [folders](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/raw/main/Files/RP3Plus.zip)
* Place the extracted folder into the internal or external storage of your device
* It should look like: `roms\systemname`

</details>

<details>
<summary>Setup Micro SD Card (Portable Storage) (Optional)</summary>
<br>

* Format Micro SD Card as exFat or NTFS via PC
* Insert Micro SD Card into Retroid Pocket 3 Plus device
* Select the dropdown from the notification bar > SET UP
* Select `Portable Storage`
* This will not format your Micro SD Card
* Portable Storage cannot be used to install apps
* Some emulators might not be able to read or write to the Portable Storage

</details>

<details>
<summary>Setup Micro SD Card (Handheld Storage) (Optional)</summary>
<br>

* Insert Micro SD Card
* Select the dropdown from the notification bar > SET UP
* Select Handheld Storage > Format
* This will format your Micro SD Card
* Handheld Storage can be used to install most apps

</details>

<details>
<summary>Install Apps Dropdown</summary>
<br>

We will now go through installing apps:

* To install apks: Open the `Files` app > Locate & open the apk > Insatll
* Install the latest stable [RetroArch](https://buildbot.libretro.com/stable/1.13.0/android/RetroArch.apk) apk.
* Install the latest [Daijishou](https://github.com/magneticchen/Daijishou/releases) apk.

</details>

### 2a. BIOS Folder

<details>
<summary>BIOS Folders Dropdown</summary>
<br>

* You will need to acquire BIOS by yourself. 
* Place your RetroArch BIOS in the default RetroArch BIOS folder: `RetroArch\system`
* You can find a list of systems that require bios [here](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/Emulators-and-Formats#emulator-list)

</details>

### 2b. Roms Folder

<details>
<summary>Roms Folder Dropdown</summary>
<br>

* You will need to acquire roms by yourself. 
* Place your roms inside the `rom\systemname` folder
* You can find a list of each systems file extension [here](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/Emulators-and-Formats#emulator-list)

</details>

# 3. RetroArch

#### 3a. Auto Configured RetroArch Files

<details>
<summary>Setup Wizard Dropdown</summary>
<br>

* Requires computer to add file
* Do not use with RetroArch AArch64 or 32bit
* Preconfigured to the `roms\systemname` folder inside the internal storage
* Right-Click > Save Link As

Name|Link|Folder
:---|:---|:----|
RetroArch.cfg|[Download](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/raw/main/Configs/RetroArch/retroarch.cfg)|`Android\data\com.retroarch\files`

* Right Click > Save Link As
* Download only one cfg your RP3+ control style currently set too (Android Settings > Handheld Settings > Input > Controller Style)

Control Config|Download
:-------------|:-------
Retro Style|[Download](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/raw/main/Configs/RetroArch/Retroid%20Pocket%20Controller.cfg)
Xbox Style|[Download](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/raw/main/Configs/RetroArch/X-Box%20Controller.cfg)

* To Add:
* Open the `Files` App > Long press the config file > Select `Copy to...` or `Move to...`
* Select `☰` on top left > Select `RetroArch` from the list
* Select the `autoconfig` folder
* Select `android` > Select `Copy` or `Move`
* If the A/B is flipped: Open RetroArch > Settings > Input > Menu Controls > Menu Swap Ok and Cancel > Save Configuration

</details>

#### 3b. Manual RetroArch Setup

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

# 4. Download Cores

<details>
<summary>Core Downloader Dropdown</summary>
<br>

* Open RetroArch > `Main Menu` > `Online Updater` > `Core Downloader` > Download the cores you want

</details>

# 5. Daijishou Setup

<details>
<summary>Daijishou Dropdown</summary>
<br>

* Open Daijishou > Select `Download` > Select the platforms you want to add > Ok
* Highlight Platform > Select `Paths` > Locate the platforms folder > Ok > `Sync`
* Double Check it's loading RetroArch by clicking 🖊️ icon > Scroll down to `Player Settings` > Make sure the default player drop-down has `RetroArch` selected

</details>

<details>
<summary>Daijishou Images Dropdown</summary>
<br>

Steps|
:----|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/dai1.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/dai2.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/dai3.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/dai4.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/dai5.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/dai6.png)|
![](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/blob/main/Images/setup/dai7.png)|

</details>