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

### Prepare Folders

We will be using the internal storage of the Retroid Pocket 3 Plus:

* Download these folders
* Place the extracted folder onto the internal storage of your device
* It should look like: `roms\systemname`

### Installing Apps

We will now go through installing apps:

* To install apks: Open the `Files` app > Locate & open the apk > Insatll
* Install the latest stable [RetroArch](https://buildbot.libretro.com/stable/1.13.0/android/RetroArch.apk) apk.
* Install the latest [Daijishou](https://github.com/magneticchen/Daijishou/releases) apk

### Auto RetroArch Setup

Install the following cfg file:

* Note that you will need to a computer to locate this folder
* If you downloaded RetroArch Aarch64 or 32bit DO NOT USED THIS CFG FILE
* Manual Setup can be found [here]()

File|Folder
:---|:---
[RetroArch.cfg]()|`Android\data\com.retroarch\files`

#### Manual RetroArch Setup

<details>
<summary>Manual Setup</summary>

* INSERT SETUP HERE

<br>
</details>

### BIOS folder

* You will need to acquire BIOS by yourself. 
* Place your RetroArch BIOS in the default RetroArch BIOS folder: `RetroArch\system`
* You can find a list of systems that require bios [here]()

### Roms folder

* You will need to acquire roms by yourself. 
* Place your roms inside the `rom\systemname` folder
* You can find a list of each systems file extension [here]()

### Daijishou Setup

* Open Daijishou > Select `Download` > Select the platforms you want to add > Ok
* Highlight Platform > Select `Paths` > Locate the platforms folder > Ok > `Sync`
* Double Check it's loading RetroArch by clicking 🖊️ icon > Scroll down to `Player Settings` > Make sure the default player drop-down has `RetroArch` selected