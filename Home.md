<H1 align="center">
ATTENTION! dArkOS has replaced ArkOS.  ArkOS will no longer be maintained effective immediately.  The ArkOS repository will be maintained for historical purposes only.  Thank you for your support!</H1>

For more information on dArkOS, go to [https://github.com/christianhaitian/dArkOS/wiki](https://github.com/christianhaitian/dArkOS/wiki)

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/donate?hosted_button_id=RC72LJ4SSERSU)

<p align="center"><img width="200" height="100" src="https://github.com/christianhaitian/arkos/raw/main/devices/ArkOSLogoOreoTransparent.bmp">
</p>
<p align="center"><img width="540" height="380" src="https://github.com/christianhaitian/arkos/raw/main/pics/gamemix2.gif">
</p>

The overarching goals of ArkOS is as follows:
1. Highly customizable 
1. Performance
1. Online Updates (Won't require SD card reflashing unless there are major structural changes like file system changes.)
1. Ease of use

This OS came about from an initial fork of [The Retro Arena](https://techtoytinker.com/theretroarena) to support a roms folder on a NTFS partition so that the management of roms could be done by simply putting you SD card into an appropriate card reader on a Windows 10 computer.  Through various upgrades and tweaks overtime, it has diverged significantly from TheRA and it's time to rebrand this distro.  With suggestions provided by community members, ArkOS was chosen.  Short for **Another ~~rk3326~~ rockchip Operating System**.

It is based on Ubuntu 19.10 and has both a 64 bit and 32 bit userspace to offer as broad of an opportunity for incorporating support for various video game system emulators and ports as possible.  This OS offers the following capabilities:

-  Emulates over 90 gaming systems
-  Support for over 800 ports via [PortMaster](https://portmaster.games/)
-  The roms folder is on a separate exfat partition for easy management of roms and bios files from a Linux, Mac OS X, or Windows 10 1703 or newer computer without needing a separate program.  Just pop the micro SD card into a card reader and look for the drive letter named EASYROMS and start loading and managing your roms and bios files there.
    - FOR WINDOWS 10 1703 or newer USERS:  If you don't see a drive letter named EASYROMS when you plug the SD card into a card reader, it's most likely that Windows did not automatically assign a drive letter to that partition on your SD card.  This can be resolved by going to disk management (type disk management in the search bar in Windows 10 and select the first control panel app that comes up at the top as the best match), then going to the SD card with the EASYROMS partition label, then assign a drive letter to the EASYROMS partition by right clicking on the EASYROMS partition and selecting Assign Drive Letter or Change Driver letter and Path, then follow the directions from there.  Once completed, the drive should show up under My Computer.  You typically only need to ever do this once on the Windows machine.

- [Emulationstation-FCAMOD](https://github.com/christianhaitian/EmulationStation-fcamod) is the frontend used.
  - Allows for core changes per system and per game. See FAQ for more information about this.
  - Much faster loading speed especially with large game libraries versus the regular Emulationstation frontend install.
  - Supports more themes like EmuElec's carbon theme available through JohnIrvine's [ThemeMaster](https://github.com/JohnIrvine1433/ThemeMaster).
- Option to use Retroarch as the main frontend by holding the B button during boot and selecting Retroarch while in the Boot and Recovery Tool menu (BaRT).
  - In this mode, no additional tools or standalone emulators are accessible. This means no NDS, no standalone PSP, no TI99, and no standalone yabasanshiro. To enable remote services, you must do so through BaRT. To use a File Manager, you must do so through BaRT. Of course, you can always just switch back to Emulationstation anytime as well and access these standalone emulators and tools.
-  [Retroarch](https://github.com/libretro/RetroArch) is the primary frontend for Libretro emulators which the majority of the emulators in this OS make use of.
-  Remote access services (SSH and Samba) are disabled by default for security and reduced resource usage.  They can be enabled by going to **Options** and selecting **Enable Remote Services** from the Emulationstation menu.
-  Stability tweaks for RTL8188 and RTL8812/RTL8811 wireless chipsets.  (Disabled USB and wireless chip power saving in the 8812 and 8192 drivers which causes wifi drops on these chipsets.)
-  ArkOS Browser powered by [FileBrowser](https://github.com/filebrowser/filebrowser) for managing roms via a web browser.
-  [Kodi](https://github.com/xbmc/xbmc) media player and entertainment hub for digital media. (RG353V/VS and RG503 units Only!)
-  Optimized kernel and very few running backend OS services to maximize resources for emulation performance.
-  [Pico-8](https://www.lexaloffle.com/pico-8.php) support.  Just add the contents of your purchased Pico-8 Raspberry Pi Pico-8 zip to the /roms/pico-8 folder and add your .png game files to /roms/pico-8/carts folder then load your pico-8 from the Pico-8 system in the Emulationstation menu.  You can also use Jon Bell's [Fake-08](https://github.com/jtothebell/fake-08) emulator as well starting with ArkOS v2.0 (10292022).
-  All game saves (in-game and save states) are located in respective rom folders.
-  Stable sleep mode for most of the supported RK3326 devices (Gameforce Chi, Odroid Go Advance, RK2020, RGB10, and RG351MP), the RG353M, RG353V, RG353VS, and RG503.

**For more information about the supported Emulators and Ports, click the [ArkOS Emulators and Ports](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information) information page link on the right of this page.**

**For global and emulator hotkey information, check FAQ #6 in the Frequently Asked Questions for the specific rk3326 device you have or the RG353V, RG353VS, or RG503 on the right of this page.**

# Disclaimer
**Support for this OS is made on a best effort basis and is subject to change at anytime.  I make no guarantee on support or capabilities of this image.  Use at your own risk!  I do not provide support or condone the use of preloaded images or rom packs.**

# Instructions for loading

**DO NOT USE BALENA ETCHER WITH THIS IMAGE!** There has been reports of various strange issues and inconsistent performance using Etcher for this image.

**DO NOT MANUALLY EXPAND THE EASYROM PARTITION AS THIS WILL BE DONE AT FIRST BOOT OF THIS IMAGE.  Manually expanding the partition prior to the first boot of this distro will cause the distro to hang and not complete the boot up process.  If the partition expansion fails for some reason, you can use tools such as Gparted for linux or Minitool Partition Wizard for Windows to expand the partition.**

**This image requires a minimum of an 8GB micro SD card.  A 16GB micro SD card or bigger is highly recommended for the best experience!  Do not use low quality or no name brand SD cards.  Those will most likely fail quickly, cause inconsistent emulation performance, or fail in booting up.**  

**It is recommended that you use a good name brand SD card such as Sandisk, Samsung, or PNY.  For a dependable list of good name brand cards, please check this [link](https://www.techradar.com/news/best-sd-and-microsd-memory-cards).**  

**Make sure to buy your SD cards from a trusted retail source.  In the United States of America, Wal-Mart, Best Buy, and Target are good sources.  Online, SD cards shipped and sold by Amazon are best.  Example of such is in this [link](https://www.amazon.com/Samsung-Electronics-microSDXC-Adapter-MB-ME256HA/dp/B08879MG33/ref=sr_1_1?dchild=1&keywords=evo%2Bselect&qid=1596658478&sr=8-1&th=1)**

-  Windows 10 users:  (**Please be sure you do not have Paragon Linux File Systems for Windows installed.  It will cause issues with completing these steps and may corrupt the SD card in the process.**)
   -  Download the image from from one of the links at bottom of this page.        
   -  Uncompress the image with 7zip (Can be downloaded from https://www.7-zip.org/download.html)
   -  Use a program such as USB Image Tool by Alexander Beug (https://www.alexpage.de/usb-image-tool/download/) (Recommended) or Win32DiskImager (Works Fine) (https://sourceforge.net/projects/win32diskimager/) to flash to a 8GB micro SD card or larger.  (16GB micro SD card or bigger highly recommended!)
        - **DO NOT USE BALENA ETCHER WITH THIS IMAGE.**  There has been reports of various strange issues and inconsistent performance using Etcher for this image.
        - Once the image has been completed, Windows may ask you if you want to format the SD card.  MAKE SURE TO CLICK CANCEL ON THIS QUESTION!  If you let it format the SD card, you will need to install the image again.
   -  Insert into your rk3326 or rk3566 device and power on the device.
   -  Device will reboot twice as it expands the NTFS partition and converts it to exfat to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS exfat partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
      - **Do not delete any of the existing folders in the EASYROMS (roms) folder or any of their existing contents.  There are some dependencies in some of these folders (ex. PSP and NDS) that's needed for those emulators to work correctly.**
   -  Insert the SD card back into your rk3326 device and power it on if you removed it to load your roms or reboot you device and enjoy!
   -  (**Tip**) There are additional updates that are made available from time to time.  You can apply them by going to the options menu and clicking on Update.  Make sure you're wifi adapter is plugged in and connected to your wireless network.  You must have a reliable internet connection for these online updates to complete successfully when available.

-  Mac OS X users (Instructions are untested): \
**Option 1**
   -  Download and install the [ApplePi-Baker](http://www.tweaking4all.com/hardware/raspberry-pi/macosx-apple-pi-baker/) application if you don't have it already.
        - **DO NOT USE BALENA ETCHER WITH THIS IMAGE.**  There has been reports of various strange issues and inconsistent performance using Etcher for this image.
   -  Download the compressed .xz image from from one of the links at bottom of this page.         
   -  Extract the image file from the downloaded .xz file with [The Unarchiver](http://unarchiver.c3.cx/) or [Keka](http://www.kekaosx.com/en/) or tool that can uncompress .xz files.
   -  Insert the SD card into your SD card reader.
   -  Run ApplePi-Baker
   -  Click on the Select Disk(s) test or the hard drive icon and select your SD card.
   -  Click on the Restore.
   -  When the restore task has been completed, safely eject the SD card.
   -  Insert into your rk3326 or rk3566 device and power on the device.
   -  Device will reboot twice as it expands the NTFS partition and converts it to exfat to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS exfat partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
      - **Do not delete any of the existing folders in the EASYROMS (roms) folder or any of their existing contents.  There are some dependencies in some of these folders (ex. PSP and NDS) that's needed for those emulators to work correctly.**
      - Be careful that your Mac doesn't add any extra characters at the end of your files.  This has been a known issue of why roms don't show up in the menu when added from a Mac with the use of a SD card reader.
   -  Insert the SD card back into your rk3326 device and power it on if you removed it to load your roms or reboot you device and enjoy!
   -  (**Tip**) There are additional updates that are made available from time to time.  You can apply them by going to the options menu and clicking on Update.  Make sure you're wifi adapter is plugged in and connected to your wireless network.  You must have a reliable internet connection for these online updates to complete successfully when available.

**Option 2** (Thanks to [j-rahman](https://github.com/christianhaitian/arkos/issues/824#issue-1965728211) for the suggestion)
   -  Download the compressed .xz image from from one of the links at bottom of this page.         
   -  Extract the image file from the downloaded .xz file with [The Unarchiver](http://unarchiver.c3.cx/) or [Keka](http://www.kekaosx.com/en/) or tool that can uncompress .xz files.
   -  Insert the SD card into your SD card reader.
   -  Identify your sd-card using `diskutil list`. The device id should be something like `/dev/disk5`.
   -  Unmount the sd-card using `diskutil unmountDisk /dev/disk5`.
   -  Flash using something like `sudo dd if=ArkOS_<Name>.img of=/dev/rdisk5 bs=4M status=progress`.
   -  When the restore task has been completed, safely eject the SD card.
   -  Insert into your rk3326 or rk3566 device and power on the device.
   -  Device will reboot twice as it expands the NTFS partition and converts it to exfat to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS exfat partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
      - **Do not delete any of the existing folders in the EASYROMS (roms) folder or any of their existing contents.  There are some dependencies in some of these folders (ex. PSP and NDS) that's needed for those emulators to work correctly.**
      - Be careful that your Mac doesn't add any extra characters at the end of your files.  This has been a known issue of why roms don't show up in the menu when added from a Mac with the use of a SD card reader.
   -  Insert the SD card back into your rk3326 device and power it on if you removed it to load your roms or reboot you device and enjoy!
   -  (**Tip**) There are additional updates that are made available from time to time.  You can apply them by going to the options menu and clicking on Update.  Make sure you're wifi adapter is plugged in and connected to your wireless network.  You must have a reliable internet connection for these online updates to complete successfully when available.

-  Linux users (Instructions are based on Ubuntu 16.04 as this is the Linux OS I use):
   -  Download the image from from one of the links at bottom of this page.         
   -  Uncompress the image with 7zip (From terminal, you can install this by doing sudo apt-get install p7zip-full p7zip-rar)   
   -  For those with Ubuntu based systems, you can use the Disks app to image to a 8GB micro SD card or larger.  (16GB micro SD card or bigger highly recommended!)
       - If you're using some other flavor of Ubuntu like Xubuntu that doesn't have Disks installed by default, you can install the disks app by typing sudo apt install gnome-disks from terminal.
   -  You can also use DD in Linux to image the sd card.  Review the instructions [here](https://github.com/christianhaitian/arkos/issues/785?notification_referrer_id=NT_kwDOAV6AULM3NjgzMDU3ODAyOjIyOTcwNDQ4#issue-1891240493) for more information on this.
   -  Insert into your rk3326 device and power on the device.
   -  Device will reboot twice as it expands the NTFS partition and converts it to exfat to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS exfat partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
      - **Do not delete any of the existing folders in the EASYROMS (roms) folder or any of their existing contents.  There are some dependencies in some of these folders (ex. PSP and NDS) that's needed for those emulators to work correctly.**
   -  Insert the SD card back into your rk3326 device and power it on if you removed it to load your roms or reboot you device and enjoy!
   -  (**Tip**) There are additional updates that are made available from time to time.  You can apply them by going to the options menu and clicking on Update.  Make sure you're wifi adapter is plugged in and connected to your wireless network.  You must have a reliable internet connection for these online updates to complete successfully when available.

## Download Links

**CHI** - [GDrive](https://drive.google.com/file/d/1KGaufjgu-g6C38KHaqpBOLl7cYGXfKk8/view?usp=sharing) | [Mega](https://mega.nz/file/fN5VGCQS#hFWq3m-1IXBrZJt48C6uFRfS48ozZeDS23osTxZygKI) | (Updated 12/24/2024) MD5:BC591AC69F579DB02C6296667876C2AB
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/chi-changelog) | [CHI - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---CHI)

**RG503** - [GDrive](https://drive.google.com/file/d/1my4BOVTDzkwRfpgZnlNobDvVcontCYmy/view?usp=sharing) | [Mega](https://mega.nz/file/bQpEXZaR#FlXFLbJxb4oo4SpsN1DMdfEIahlXBW2isQxdPZkx4Pg) | (Updated 02/09/2025) MD5:857DD7ADB2F0E3B9FC34F5380FE8D2A0
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rg503-changelog) | [RG503 - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG503)

**RG353V/RG353VS** - [GDrive](https://drive.google.com/file/d/1656b6scrunYEqAZ3w8wzatWxQ5LE9J4v/view?usp=sharing) | [Mega](https://mega.nz/file/OR5RyIII#e6w2tar3RierQy270jCbBSukhlQdTXkulTi-qwGNXpw) | (Updated 02/09/2025) MD5:F8EDEC54D7E24CBD15878156D8A82BD0
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rg353v-changelog) | [RG353V - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG353V)

**RG353M** - [GDrive](https://drive.google.com/file/d/1-jugxkTm8SMjOlH5QY7SEXBSPd24Iv84/view?usp=sharing) | [Mega](https://mega.nz/file/SAR3DbBZ#Bb2iTbJw0qhyr-jJVIRPJeMwgFeva4UnmLJVqceG09k) | (Updated 02/09/2025) MD5:E3F30909750E1D68284A37268A199703
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rg353m-changelog) | [RG353M - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG353M)

**RGB20 Pro** - [GDrive](https://drive.google.com/file/d/1QG5WgSsE4vgtUogkCnh9OsE-YRfeVOpB/view?usp=sharing) | [Mega](https://mega.nz/file/6B51FSKS#2ELPGQqTCe-dwK9Jz4S9uVf45PeyFUmtg5LsoyqWSEg) | (Updated 02/09/2025) MD5:72E9ED6228073134D624A15A401B7F86
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rgb20pro-changelog) | [RGB20 Pro - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RGB20PRO)

**RGB30** - [GDrive](https://drive.google.com/file/d/1_rYO1qe_T1GxZMUZdeXVP_kLgxEJPqHl/view?usp=sharing) | [Mega](https://mega.nz/file/vMpwnQDD#_swmli9Z2ydfUOjQPAXZjA5pXecHC5OchYEUTVuH79E) | (Updated 02/09/2025) MD5:2BA3403E9975D0F6D4DE9D17C5D41FB7
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rgb30-changelog) | [RGB30 - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RGB30)

**RK2023** - [GDrive](https://drive.google.com/file/d/1s6vcCiKO0MqeMzVTRPBRBdmUMsd--qo3/view?usp=sharing) | [Mega](https://mega.nz/file/fYhyxbpA#E0ak6u4pj5pFS2TVmuLh1BKowcK5d2rg1b4MNC-1Nn4) | (Updated 02/09/2025) MD5:4306BAED8B719E6D0FE39512FEDD1A1E
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rk2023-changelog) | [RK2023 - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RK2023)

**RG351V** - [GDrive](https://drive.google.com/file/d/1bDsWLzSR--js8esYoFm9FoEleA9Dzeal/view?usp=sharing) | [Mega](https://mega.nz/file/SMpzTZZR#iJrAVd_M9KPqP_7GAKiQmJBlBKErBC3yLBktP1Z8Qgs) | (Updated 12/24/2024) MD5:1D94A24F27E270EA769DA6EB44C9AA03
 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rg351v-changelog) | [RG351V - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG351V)

**R35S** - [GDrive](https://drive.google.com/file/d/1agOAKg52lPL_ZfjTORfQF68rT6t0WnOA/view?usp=sharing) | (Original 32GB Stock OS. Make sure to update via wifi for the latest emulators and other improvements.  As a better more up to date solution, you can use the custom image maintained by AeolusX.  More information about it is available [here](https://github.com/AeolusUX/ArkOS-R3XS).  You can still reference the [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rg351mp-changelog) and [RG351MP - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG351MP) available thorough this wiki.

**RG351MP/RGB10X** (**Will not work for the the RG351P or RG351M!**) - [GDrive](https://drive.google.com/file/d/1ut5L6NTDNOuCsnU-sZfQxZLjAwr1ISzQ/view?usp=sharing) | [Mega](https://mega.nz/file/rdhBnRJA#vx1ZO2lv5GF-vnxenGlOgQec_8DZuv3-m-rHdREf7kk) | (Updated 12/24/2024) MD5:3176F0F0747B3D8918D059DECAF7A598 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rg351mp-changelog) | [RG351MP - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG351MP)

**RG351P/RG351M (**Will not work for the the RG351MP!**) [Announcement](https://github.com/christianhaitian/arkos/wiki/Announcement)** - [GDrive](https://drive.google.com/file/d/1HFHsqlDo1mwDCQWD6edIZSkuX6ERSq0c/view?usp=sharing) | [Torrent](https://github.com/christianhaitian/arkos/raw/main/ArkOS_RG351P_Final.7z.torrent) | (Updated 05/01/2021) MD5:397CE9322205E2042A62F54E770F949E 
 | As a better more up to date solution, you can use the custom image maintained by WuMMLe and Slayer366 [here](https://github.com/wummle/arkos/releases) . | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rg351p-changelog) | [RG351P - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RG351P)

**OGA 1.0/RK2020** - [GDrive](https://drive.google.com/file/d/10B23VWCzDzDdG1NpQLgzRvjwJPuW-3i5/view?usp=sharing) | [Mega](https://mega.nz/file/zMYhRYhD#41_b30tHb1gQE_ZSEKmw1bn31ykLxwFPNkKSuge2k3I) | (Updated 12/24/2024) MD5:029A23DD312F2409DA9B413BC8618303 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rk2020-changelog) | [RK2020 - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RK2020)

**OGA 1.1/RGB10/RGB10s/RGB20/V10** (**Will not work for the the RGB20s or RGB10Max units!**) - [GDrive](https://drive.google.com/file/d/1c2f77jMpakgMBHmVEvaM32VBXBL95nJa/view?usp=sharing) | [Mega](https://mega.nz/file/WAQQiL6K#rXrAWobpmLUGWgMCC4gqWOags9VeGaCvjzmzG9EheCk) | (Updated 12/24/2024) MD5:A1541E40E8CDC2DE33AE082732EBB9B3 | [Changelog](https://github.com/christianhaitian/arkos/raw/main/changelogs/rgb10-changelog) | [RGB10 - FAQ](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---RGB10)

# Credits and Thanks
Slaminger for the [TheRA](https://techtoytinker.com/) OS that helped inspire me to build and provide ArkOS \
[Hardkernel](https://www.hardkernel.com/) for being a strong supporter of developers and providing various resources \
[Libretro](https://www.libretro.com/) for the great open source emulators and retroarch frontend \
valadaa48 for various assistance and all his work on the original rk3326 device, the Odroid Go Advance. \
OtherCrashOverride for the retrorun emulator ppsspp-go and other work. \
luali for kernel and dtb for the RG351P, and various other assistance requests. \
shantigilbert for various assistance and great sources in [EmuELEC](https://github.com/EmuELEC/EmuELEC/wiki) \
Retropie team for great sources in [Retropie](https://github.com/RetroPie) \
Batocera team for great sources in [Batocera](https://github.com/batocera-linux/) \
AmberElec team for various assistance and great sources in [AmberELEC](https://amberelec.org/) \
fewt and the JelOS team for various assistance and great sources in [JelOS](https://github.com/JustEnoughLinuxOS/distribution/wiki) \
[Anbernic](https://anbernic.com/) for providing hardware to developers like myself so I could release this OS on them \
[GameForce](https://gameforce.fun/) for providing the Chi hardware to developers like myself so I could release this OS on it \
[Powkiddy](https://powkiddy.com/) for providing rk3566 hardware to developers like myself so I could release this OS on it \
npaladin2000 for donation of the RG351P device so I could release this OS on it \
[RetroGameCorps](https://retrogamecorps.com/) for the youtube review \
[Emulation Dojo](https://www.youtube.com/channel/UCsAO6HXaLZnfyv326c78gtQ) for youtube game play videos \
That One (Seong) for assistance with libretro core updates and lzdoom port \
BadBrent for advice \
RadioMan for testing and feedback \
IggyV for testing and feedback \
Jetup for bootlogo fix, suggestions, theme updates, ports, testing and feedback \
Romadu for testing, feedback, ports and and other assistance \
Tiduscrying for ArkOS logo, themes, testing and feedback \
plex for testing and feedback \
WadaKatsu for testing and feedback \
Rex for testing and feedback \
TadMSTR for testing, feedback and torrent seeding \
RayLancer for bootlogo design, testing and feedback \
animeware for feedback and support \
silt247 for the Cannonball, Cave Story, Doom 1 and Doom 2 ports package \
Last but not least, the emulation community as whole for embracing this work!

I may have missed others and will update this area as I become aware.

# Donate
Like my work on this?  Want to say thank you?  Buy me a cup of tea. :) \
[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/donate?hosted_button_id=RC72LJ4SSERSU)

# Connect
For questions, comments and feedback related to this distro or RK3326 and RK3566 devices in general, find us on the Retro Game Handhelds Discord using this [link](https://discord.gg/wurh4WM)

# Reviews
[![ArkOS Image](https://retrogamecorps.files.wordpress.com/2020/11/arkos-thumbnail.png?w=720)](https://youtu.be/YBYMKrf775o)
[![ArkOS Image](https://i.ytimg.com/vi/CB505_0avG8/hqdefault.jpg)](https://youtu.be/CB505_0avG8)