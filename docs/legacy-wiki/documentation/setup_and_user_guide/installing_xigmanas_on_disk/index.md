<div class="dokuwiki export">

﻿

# Installing XigmaNAS on disk

<div class="level1">

<div class="plugin_note notewarning">

WARNING: XigmaNAS is a standalone Operation System (<span class="abbr" title="Operating System">OS</span>) and NAS appliance.

Installing XigmaNAS wipes any existing content on the destination disk. Existing files will be deleted as part of the installation process.

The install process of XigmaNAS doesn’t support Dual-boot.

Don't install XigmaNAS on disk bigger than 2TB (XigmaNAS support these disks as “data” disk only, not as system boot disk).

</div>

*This description assumes the XigmaNAS PC hardware is capable of booting from a CD-Rom and has a boot Drive (this can be a USB flash drive, CF card, or HDD) and should have one or more Hard Drives for storage.* \* Download the XigmaNAS ISO and burn the image onto a CD-Rom.

- <div class="li">

  Place the XigmaNAS CD in the CD-Rom and boot from CD (Don't connect your flash device at this moment, connect it until you see the console menu below, otherwise LiveCD will write its default configuration file to the root of your flash device lead to the following installation fail).

  </div>

- <div class="li">

  Wait until the XigmaNAS Console Setup Menu comes up

  </div>

- <div class="li">

  If you want to install XigmaNAS to flash devices, connect it now, XigmaNAS will display new device information on the screen, press Enter to back to console menu

  </div>

![boot from iso](assets/documentation/webgui_interface_and_setup/boot_from_iso.png)

- <div class="li">

  select option 9 to install XigmaNAS on your hard disk/flash devices

  </div>

<!-- -->

- <div class="li">

  You can choose to have a single HDD installation (option 2 or 3 below), that is - have a XigmaNAS boot partition and a second one on the same HDD as Storage(DATA).

  </div>

**If you select 1:**

-------------XigmaNAS Embedded Install Options Menu-------------\
\
1) Install 'Embedded' OS/GPT on HDD/SSD/CF/USB (Preferred)\
2) Install 'Embedded' OS/EFI on HDD/SSD/CF/USB (Preferred)\
3) Install 'Embedded' OS/MBR on HDD/SSD/CF/USB (Legacy)\
4) Install 'Embedded' OS/GPT without SWAP/DATA (For Expert)\
5) Install 'Embedded' OS/MBR without SWAP/DATA (For Expert)\
\
             \< OK \>             \< Exit \>

XigmaNAS 'Embedded' installer for HDD, SSD, CF or USB flash drive.\
\
- Create GPT partition 1, for bootcode\
- Create GPT partition 2, using UFS, 1024MB size for OS image.\
- Create GPT partition 3, as SWAP partition\
- Create GPT partition 4, using UFS, for DATA\
- Uses a RAM disk to limit read/write access to the device\
\
Warning: There will be some limitations:\
1. This will erase ALL partition and data on the destination disk!\
             \< OK \>             \< Cancel \>

This option would install XigmaNAS on a drive entirely dedicated for <span class="abbr" title="Operating System">OS</span> (this drive cannot be used for storage). It’s the recommended option if you are using CF card, flash drive or USB Key

- <div class="li">

  Select the Source CD drive (acd0 for example if you have only one ATA CDROM drive).

  </div>

- <div class="li">

  Select the Destination HDD that you want to install and boot XigmaNAS from (da0 for example if you want to install it on a USB key).

  </div>

<div class="plugin_note noteclassic">

Note - Some flash drives (SanDisk Cruzer, others) come pre-installed with an emulated, read-only CD-ROM drive holding data from the manufacturer. These should be wiped to ensure trouble-free use.

</div>

**If you select 2 or 3:** This would install XigmaNAS on a drive and the remainder of the drive will be UFS-formatted for being used for storage(DATA) by creating two partitions on the drive

- <div class="li">

  Select the Source CD drive (acd0 for example if you have one ATA CDROM drive).

  </div>

- <div class="li">

  Select the Destination HDD that you want to install and boot XigmaNAS from (ad0 for example if you want to install it on the master hard drive on the ATA channel 1).

  </div>

In both cases, once XigmaNAS is installed, follow the instructions, remove the CD and when the menu comes up again

- <div class="li">

  Pree ESC or select 'Exit' and enter to exit to the main menu

  </div>

- <div class="li">

  Select 7 to reboot the computer.

  </div>

**Use the option “4 or 5 or 6)** Upgrade an existing release from CDROM”

<div class="plugin_note noteclassic">

If you have installed it on a USB key: Ensure your computer’s BIOS is configured to boot from “USB hard drive” – some BIOS do not support this (“USB FDD” or “USB ZIP” should be tested).

</div>

After the first boot:

- <div class="li">

  Check that the menu option 9) is no longer present: If it is, then you are still booting from the CDROM.

  </div>

- <div class="li">

  Go to the <span class="abbr" title="Local Area Network">LAN</span> Interface and IP configuration section of this document.

  </div>

<div class="plugin_note noteclassic">

XigmaNAS uses FreeBSD as an underlying <span class="abbr" title="Operating System">OS</span>, and FreeBSD is not Linux!!!! The disk convention naming under FreeBSD is:

- <div class="li">

  /dev/ad0: Is the First ATA hard drive on the ATA channel 1

  </div>

- <div class="li">

  /dev/ad1: Is the Second ATA hard drive on the ATA channel 1

  </div>

- <div class="li">

  /dev/ad2: Is the First ATA hard drive on the ATA channel 2

  </div>

- <div class="li">

  /dev/acd0: Is the first ATA CD/DVD drive detected

  </div>

- <div class="li">

  /dev/da0: Is the first SCSI hard drive. USB key device under FreeBSD is using an SCSI driver, then this name can link to your USB key/drive too.

  </div>

- <div class="li">

  /dev/da0p1: The '**p**' represents an EFI/GPT partition type, and '**1**' represents the first partition on the device. This is the new standard starting from version 9.0.0.1

  </div>

- <div class="li">

  /dev/da0s1: The '**s**' represents the old standard partition type. For any filesystem other that UFS you should look for an 's' type partition.

  </div>

- <div class="li">

  /dev/raid5/RAIDname: 'RAID' is only the array device.

  </div>

- <div class="li">

  /dev/raid5/RAIDp1: This is the filesystem on the RAID device.

  </div>

</div>

</div>

</div>
