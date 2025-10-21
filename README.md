# Ventura Hackintosh EFI for XPS 15 9570 and Precision 5530
![Screenshot](images/Preview.png)

### ⚠️ Please read [here](#introduction) before anything
### ℹ️ Specs for my Precision 5530
| Device Name           | Status                | Notes                                                                 |
|------------------------|-----------------------|------------------------------------------------------------------------|
| CPU                   | ✅ Working             | i7-8850H (2.6Ghz  6 cores  12 threads) (close to i7-9750H)             |
| dGPU                  | ❌ Disabled via SSDT   | NVIDIA Quadro P2000/P1000 Mobile (Optimus)                             |
| iGPU                  | ✅ Working             | Apple GuC loaded                                                       |
| SSD                   | ✅ Working             | WD Blue SN580 (replaced)                                               |
| RAM                   | ✅ Working             | 16GB 2667MHz DDR4 SODIMM                                               |
| Speakers/Headphones   | ✅ Working             | To get headphones working see [Audio](#-audio)                         |
| Built-in Microphone   | ✅ Working             | Flawless                                                               |
| Webcam                | ✅ Working             | Flawless                                                               |
| SD Card Reader        | ✅ Working             | I disabled in BIOS, as I don't use it, and it saves me some power      |
| Power Management      | ✅ Working             | Solid power management, works native                                   |
| Sleep                 | ✅ Working             | S3 Sleep, Flawless                                                     |
| iServices             | ✅ Working             | Flawless                                                               |
| WiFi/BT               | ✅ Working             | BCM9430NG (replaced) see [Network](#-wifibluetooth)                    |
| TB/USB-C              | 🔶 Partially Working   | USB-C works fine. Thunderbolt works, but hot-plugging is broken        |
| SMBIOS                | ✅ Working             | See [SMBIOS](#-smbios)                                                 |

# Introduction
Firstly, I am not responsible for any destroyed/bricked firmware, laptops, etc.
Please know that the *XPS 15 9570* and *Precision 5530* share the same motherboard, the differences:

### 💻 Hardware Comparison
| **Precision 5530**        | **XPS 15 9570**       |
|----------------------------|------------------------|
| i7-8850H                   | i7-8750H               |
| NVIDIA Quadro P Series     | NVIDIA GTX Series      |

Precision probably has better thermals and such, but that doesn't matter to hackintosh.

# Installation
Follow this guide if you don't know how to install this.

### Installer
1. Format **16+GB USB** to FAT32
2. Paste in downloaded `EFI`
3. Install [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases)
4. Find macrecovery.py and run any one of these in cmd:

| MacOS Version              | Command                                                                 |
|-----------------------------|--------------------------------------------------------------------------|
| Big Sur (11)               | `py macrecovery.py -b Mac-42FD25EABCABB274 -m 00000000000000000 download` |
| Monterey (12)              | `py macrecovery.py -b Mac-FFE5EF870D7BA81A -m 00000000000000000 download` |
| Ventura (13) **(Current)** | `py macrecovery.py -b Mac-4B682C642B45593E -m 00000000000000000 download` |
| Sonoma (14)                | `py macrecovery.py -b Mac-226CB3C6A851A671 -m 00000000000000000 download` |
| Sequoia (15) **(Latest)**  | `py macrecovery.py -b Mac-937A206F2EE63C01 -m 00000000000000000 download` |

4. It will give you a `com.apple.recovery.boot` folder
5. Paste `com.apple.recovery.boot` folder the USB root, along side the `EFI`
6. You will notice, there are 2 config.plist
7. one is for 1080p and one is for 4k displays
8. rename the one you have to `config.plist` and delete the other.

*Your Bootable USB has now been created*

### ⚙️ BIOS Settings
BIOS 1.31.0 (Precision) or BIOS 1.27.0 (XPS)

**Disable**
* TPM
* Secure Boot
* Wireless Control

**Enable**
* SpeedShift
* AHCI Mode
* SpeedStep
* All Cores
* HyperThreading
* VT-x
* VT-d
  
### ⚙️ Advanced BIOS (REQUIRED)
You will need to change some Advanced BIOS settings you usually can not see.
3. In BIOS make a **boot entry** pointing to `USB/EFI/BOOT/modGRUBShell.efi`
4. Boot into it
5. Run these commands:

| Command              | Name               |
|-----------------------|--------------------|
| `setup_var 0x5BD 0x00` | CFG-Unlock         |
| `setup_var 0x659 0x00` | Overclocking Lock  |
| `setup_var 0x5AB 0x01` | PL1 enable         |
| `setup_var 0x5B1 0x01` | PL2 enable         |
| `setup_var 0x39E 0x01` | DPTF               |

Without running these, MacOS will fail to boot, and power management will be horrible.

You are now ready to boot the EFI and install MacOS.

Consult **Dortania's OpenCore Guide** to see exactly what to do after you booted.

# 🛠️ Hardware
This talks about the hardware of the device's, and involved important information that will fix certain things, and make your life much better.

### 🔈 Audio
The headphone port is buggy. If using a headset, you wont be able to use the mic without this patch.

This fork of [ComboJack](https://github.com/lvs1974/ComboJack) Fixes it.

1. `VerbStub.kext` is already loaded in the EFI, so you don't have to worry.
2. Run `bash install.sh` **inside the ComboJack_Installer folder** in terminal.
3. If it says "System Extension Blocked" or something along those lines, go into settings, privacy and secutity, scroll down and allow it.
4. Now everytime you plug in something it will ask what device it is like `Headset` or `Headphones` and this gets the mic working in headsets.

### 📶 WiFi/Bluetooth
The XPS and the Precision ships with a Intel WiFi card, which **doesn't** support continuity, airdrop, etc.

There will be 2 EFIs for intel in releases, one will be for Intel WiFi for Ventura and the for Sonoma and Seoquia

If you would like to use Intel WiFi with a previous MacOS version, replace `Airportitlwm.kext` with one downloaded [here](https://github.com/openintelwireless/itlwm/releases)

Read the instructions.txt inside the files.

I replaced the intel card with a **BCM94360NG**

WiFi works flawlessly with no extra kexts, but the BCM94360NG has a driver bug where it only has **half the Wi-Fi speed.**

This can be fixed by loading into Linux/Windows with proper drivers, then warm booting back to MacOS, but takes time and I dont need full speeds anyways.

Unfortunately, the laptop doesnt have enough room to include an adapter for an official apple wireless card.

After Ventura, for broadcom cards you will need to use OCLP post-install (requires SIP to be disabled) for it to work.

For Sonoma+ you will need extra patches please see [here](https://github.com/5T33Z0/OCLP4Hackintosh/blob/main/Enable_Features/WiFi_Sonoma.md)

**Some other cards:**

Note: **These cards may not be Apple Genuine,** so they may not work with *continuity/airdrop*. **Do your own research on these cards.** Likely these will need AirportBrcmFixup and BrcmFirmwareData/RAM3 kexts.
1. Dell DW1830 (BCM943602BAED)
2. Dell DW1560 (BCM94352Z)
3. Dell DW1820a (BCM94350ZAE)

### 📺 Display
**Make sure you use the right config.plist** for your resolution (FHD/4K)

**Enable subpixel antialiasing for FHD screens**

`defaults write -g CGFontRenderingFontSmoothingDisabled -bool NO`

Revert

`defaults write -g CGFontRenderingFontSmoothingDisabled -bool YES`

### 🔋 Power Management/Sleep
*Power Management is flawless,* natively, on Ventura with SSDT-PLUG.aml loaded (better battery than Windows).

This is due to disabling the NVIDIA GPU, so it doesnt draw any power, improving battery life.

I have not attempt, or will attempt to try Hibernation on MacOS, as is not needed, and not worth the extra hassle, thought you can try loading `HibernationFixup.kext` as some users report success.

For S3 Sleep to work correctly, execute the following:

```
sudo pmset -a hibernatemode 0
sudo rm -f /var/vm/sleepimage
sudo mkdir /var/vm/sleepimage
sudo pmset -a standby 0
sudo pmset -a autopoweroff 0
sudo pmset -a powernap 0
sudo pmset -a proximitywake 0
```

### ℹ️ SMBIOS
You will need to install [ProperTree](https://github.com/corpnewt/ProperTree) for this.

**Mount your EFI (if on your SSD)** 

Open your `config.plist`

Go to **`PlatformInfo > Generic`**

Install [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)

1. Run the command
2. Select `1` to Update/Install MacSerial
3. Select `3` and input what SMBIOS to use. **Here is what you should use depandant on your CPU:**
   
| CPU        | SMBIOS           |
|-------------|------------------|
| Any i9      | MacBookPro16,1   |
| i7-8850H    | MacBookPro16,1   |
| i7-8750H    | MacBookPro15,1   |
| Any i5      | MacBookPro15,1   |

4. Check if the serial generated is valid
5. If invalid, enter the plist, and save.
6. If valid, generate another.

## Undervolting
**DO THIS AT YOUR OWN RISK**

This helps battery life, keeping laptop cool, all for the same performance.

Install [VolatgeShift](https://github.com/sicreative/VoltageShift/blob/master/voltageshift_1.25.zip)

Put Kext in EFI/OC/Kexts

Do **OC Snapshot** of `config.plist` in ProperTree (Ctrl/Cmd + R)

(optional, but convinient) put `VoltageShift` in home folder

Do `./voltageshift offset <CPU> <GPU> <CPUCache>`

My offsets `./voltageshift offset -140 -115 -140` **(THIS IF FOR i7-8850H, DO NOT USE FOR ANY OTHER CPU)**

Once tested run this so its applied everytime

`sudo ./voltageshift buildlaunchd <CPU> <GPU> <CPUCache> <SA> <AI/O> <DI/O> <turbo> <pl1> <pl2> <remain> <UpdateMins (0 only apply at bootup)>`

To find PL1/PL2 values, do ./VoltageShift info

Allow System Extension from Privacy & Security

Mine for example:

`sudo ./voltageshift buildlaunchd -140 -115 -140 0 0 0 1 56 90 1 60`

Ensure that `VoltageShift.kext` is loaded at kernel in plist, otherwise they wont apply, and will need to disable SIP instead.

# Misc

For any issues you can see [OC-Little-Translated](https://github.com/5T33Z0/OC-Little-Translated)

## Acknowledgments
- [acidanthera](https://github.com/acidanthera) for providing most kexts and such
- [jaromeyer](https://github.com/jaromeyer) for writing a detailed guide on XPS 9570 for Catalina
- [knnspeed](https://www.tonymacx86.com/threads/guide-dell-xps-15-9560-4k-touch-1tb-ssd-32gb-ram-100-adobergb.224486) for ComboJack, and a working USB-C solution
- [bavariancake](https://github.com/bavariancake/XPS9570-macOS)
- [LuletterSoul](https://github.com/LuletterSoul/Dell-XPS-15-9570-macOS-Mojave) for providing detailed installation guides and configurations for the XPS 9570
- Everyone else involved in Hackintosh development
