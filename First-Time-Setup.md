# First Time Setup

* This setup guide will not link to any *illegal* roms, warez, or BIOS websites.

Requirements|Notes
:-----------|:----
Retroid Pocket 3 Plus|[goretroid](https://www.goretroid.com/collections/frontpage/products/retroid-pocket-3-handheld-retro-gaming-system-1)
RetroArch|[Download](https://buildbot.libretro.com/stable/1.16.0/android/RetroArch.apk)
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

* Download these [folders](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/RP3Plus.zip)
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
* Install the latest stable [RetroArch](https://buildbot.libretro.com/stable/1.16.0/android/RetroArch.apk) apk.
* Install the latest [Daijishou](https://github.com/magneticchen/Daijishou/releases) apk.

</details>

### 2a. BIOS Folder

<details>
<summary>BIOS Folders Dropdown</summary>
<br>

* You will need to acquire BIOS by yourself. 
* Place your RetroArch BIOS in the default RetroArch BIOS folder: `RetroArch\system`
* You can find a list of systems that require bios [here](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/Emulators-and-Formats)

</details>

### 2b. Roms Folder

<details>
<summary>Roms Folder Dropdown</summary>
<br>

* You will need to acquire roms by yourself. 
* Place your roms inside the `rom\systemname` folder
* You can find a list of each systems file extension [here](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/Emulators-and-Formats)

</details>

# 3. RetroArch

#### Manual RetroArch Setup

* [RetroArch Video Setup](https://youtu.be/DQhBDt9Fs04)

<details>
<summary>RetroArch Setup</summary>
<br>

Setting Category|Sub-Menu                                                                                      |Change|Note
:-------------|:---------------------------------------------------------------------------------------------|:---|:---
User Interface|On-Screen Display > On-Screen Notifications > Notification Visibility > "Load Content" Startup|Disable|
-|On-Screen Display > On-Screen Overlay > Display Overlay                                       |Disable|Leave enabled if using [overlay](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/RetroArch#adding-overlay)
-|Appearance > Scale Factor|0.90x|
-|Appearance > Layout|Handheld|
-|Menu                                                                                          |XMB|Requires Restart
-|Quit on Close Content                                                                         |CLI|
Video|Output|Vulkan|
Directory|File Browser > Select `roms/` folder||
Input|RetroPad Binds > Port 1 Controls|Setup Controls|Save Controller Profile when finished
Input|Check Hotkeys below|
Main Menu|Configuration File > Save Current Configuration

* Hotkeys

|Setting|Button|User Preference|Notes|
|:------|:-----|:--------------|:----|
|Hotkey Enable|L3||Always set this option when using Hotkeys|
|Load State|L1|✓|
|Save State|R1|✓|
|Reset Game|L2|✓|
|Quit RetroArch|R2|✓|
|Menu (Toggle)|X|✓|

</details>

# 4. Download Cores

* Open RetroArch > `Main Menu` > `Online Updater` > `Core Downloader` > Download cores

</details>

# 5. Daijishou Setup

<details>
<summary>Daijishou Dropdown</summary>
<br>

* Please follow this [guide](https://github.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/wiki/Front-Ends#daijishou) on how to add systems & game to Daijishou

</details>