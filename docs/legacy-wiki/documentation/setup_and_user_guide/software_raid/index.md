<div class="dokuwiki export">

# Disks\|Software RAID

<div class="level1">

RAID an acronym for

- <div class="li">

  redundant array of independent disks.

  </div>

- <div class="li">

  originally redundant array of inexpensive disks.

  </div>

RAID is a way of storing the same data in different places (thus, redundantly) on multiple hard disks.\
XigmaNAS provides a front end to create Software based RAID. That mean you don't need special Hardware ( mostly expensive) to setup a RAID. Currently XigmaNAS supports following RAID Levels

- <div class="li">

  JBOD - Just A Bunch Of Disks

  </div>

- <div class="li">

  RAID 0 - Block-level striping without parity or mirroring

  </div>

- <div class="li">

  RAID 1 - Mirroring without parity or striping

  </div>

- <div class="li">

  RAID 5 - Block-level striping with distributed parity

  </div>

and combinations like

- <div class="li">

  RAID 10

  </div>

- <div class="li">

  RAID 01

  </div>

Click menu Disks \> Software RAID and you see the Software RAID \> GEOM \> Management page as shown below:

![disk software raid geom management](assets/documentation/webgui_interface_and_setup/disk_software_raid_geom_management.png)From here we can setup various software raid setups.

<div class="plugin_note notetip">

For a good explanation of the different RAID-Levels see <a href="https://en.wikipedia.org/wiki/RAID" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/RAID">RAID</a>

</div>

<div class="plugin_note noteimportant">

Important - RAID does not equal backup. Even if you create a RAID array you must still keep another copy of your data in a different location.

</div>

Before you can Setup a RAID you have to prepare the disks you want to use.\
For more information about “Preparing Drives for RAID” see\
[Disks management](../disks_management/index.md)

<div class="plugin_note noteclassic">

Note - Step by step instructions for removing / replacing failed drives in SoftRAID1 and SoftRAID 5 arrays are available in [Software RAID Configuration & Management](../software_raid_configuration_management/index.md) and in FAQs:

- <div class="li">

  [How do I remove / replace a disk in a SoftRAID1 array ?](https://www.xigmanas.com/wiki/doku.php?id=faq:0059)

  </div>

- <div class="li">

  [How do I remove / replace a disk in a SoftRAID5 array ?](https://www.xigmanas.com/wiki/doku.php?id=faq:0058)

  </div>

</div>

<div class="plugin_note notetip">

**Software RAID and Encryption**

If you like to encrypt a Software RAID it is suggested to do the following steps:

1.  <div class="li">

    [Encrypt Disk](../disk_encryption/index.md)

    </div>

2.  <div class="li">

    [Format](../disks_format/index.md) as “Software RAID”

    </div>

3.  <div class="li">

    Setup your Software RAID array

    </div>

</div>

<div class="plugin_note notewarning">

It is not suggested to encrypt on top of a Software RAID, this could cause loss of data if the RAID fails.

</div>

</div>

</div>
