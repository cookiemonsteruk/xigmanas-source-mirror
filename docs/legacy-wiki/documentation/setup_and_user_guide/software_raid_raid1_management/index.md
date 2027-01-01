<div class="dokuwiki export">

# Disks\|Software RAID\|RAID1

<div class="level1">

This menu is for creating a Software RAID1 mirror. This means that all data are written to two identical disks. If one of the Disks fail the other one still contain all data. The minumum requirement are two drives of same size.

<div class="plugin_note noteclassic">

For optimal performance it is suggested to use identical harddrives.

This mean:

- <div class="li">

  same Vendor

  </div>

- <div class="li">

  same Type

  </div>

- <div class="li">

  same size

  </div>

</div>

This Software RAID module is based one GEOM Mirror.

For more Information see:

**FreeBSD Manualpage:**

- <div class="li">

  <a href="http://www.freebsd.org/cgi/man.cgi?query=geom&amp;sektion=8&amp;apropos=0&amp;manpath=FreeBSD+7.3-RELEASE" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=geom&amp;sektion=8&amp;apropos=0&amp;manpath=FreeBSD+7.3-RELEASE">geom</a> - universal control utility for GEOM classes

  </div>

- <div class="li">

  <a href="http://www.freebsd.org/cgi/man.cgi?query=gmirror&amp;apropos=0&amp;sektion=8&amp;manpath=FreeBSD+7.3-RELEASE&amp;format=html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=gmirror&amp;apropos=0&amp;sektion=8&amp;manpath=FreeBSD+7.3-RELEASE&amp;format=html">gmirror</a> - control utility for mirrored devices

  </div>

**FreeBSD Handbook**

- <div class="li">

  <a href="http://www.freebsd.org/doc/en/books/handbook/geom.html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/doc/en/books/handbook/geom.html">GEOM: Modular Disk Transformation Framework</a>

  </div>

- <div class="li">

  <a href="http://www.freebsd.org/doc/en/books/handbook/geom-mirror.html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/doc/en/books/handbook/geom-mirror.html">RAID1 - Mirroring</a>

  </div>

<div class="plugin_note noteimportant">

Important - RAID does not equal backup. Even if you create a RAID array you must still keep another copy of your data in a different location.

</div>

</div>

## Disks \| Software RAID \| RAID1 \| Management

<div class="level2">

This menu gives you and overview about existing RAID1 mirrors. The example below shows an already configured and running RAID1 out of 2x 2GB disk.

![documentation setup and user guide disk software raid1 management](assets/wiki/documentation_setup_and_user_guide_disk_software_raid1_management.png)

</div>

## Disks\|Software RAID\|RAID1\|Add

<div class="level2">

This menue is for selecting which drives do you want to use to create a RAID1.\
In this example the RAID1 shown above will be created.

***Raid name***

Select a name for your RAID array. This name will be shown on different places in the WebUI. ( example: [Disks|Format](https://www.xigmanas.com/wiki/doku.php?id=wiki:documentation_setup_and_user_guide_disks_format) )

***Type***

Shows the type of RAID you are currently creating.

***Balance algorithm***

RAID1 provide different methods how data will be read from the drive. Select the algorithm which best fits your needs.

**Round-Robin read**

Every file is read from another disk. (simplified)

**Split request**

Read files from both disks simultaneously.

**Read from lowest load**

The requested file will be read from the disk with the lowest load.

**Read from biggest priority**

This mean you can set a disk as preferred. All files will be read only from this disk, but written to both. This is used on setups with more read request while one disk is much faster or healthy then the other one.

<div class="plugin_note notetip">

For most setups **“Round-Robin read”** is a good choice. For advanced tuning see:

<a href="http://www.freebsd.org/cgi/man.cgi?query=gmirror&amp;apropos=0&amp;sektion=8&amp;manpath=FreeBSD+9.0-RELEASE&amp;format=html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=gmirror&amp;apropos=0&amp;sektion=8&amp;manpath=FreeBSD+9.0-RELEASE&amp;format=html">gmirror</a> Manualpage

</div>

***Initialize***

Check this box to create and initialize your RAID1.

------------------------------------------------------------------------

After “Applying” on **Disks \| Software RAID \| RAID1 \| Management** your RAID1 should be shown ans “COMPLETED”. After [Formating](../disks_management/index.md) and [Mounting](https://www.xigmanas.com/wiki/doku.php?id=documentation:setup_and_user_guide:documentation_setup_and_user_guide#disks_mount_point_management) your RAID is ready to use.

![documentation setup and user guide disk software raid1 management add](assets/wiki/documentation_setup_and_user_guide_disk_software_raid1_management_add.png)

</div>

</div>
