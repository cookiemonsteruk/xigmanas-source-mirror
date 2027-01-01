<div class="dokuwiki export">

# Disks\|Software RAID\|RAID0

<div class="level1">

This menu is for creating a Software RAID0 stripe. RAID0 is used to concatenate 2 or more disks to one big volume. RAID0 don't provide any parity or data security. **If one disk fail all data are lost**. A RAID0 is used to improve read speed, cause all data is striped across the disks and will be written and read to/from both disk simultaneously.

The minimum requirement are two drives of same size.

<div class="plugin_note noteclassic">

For optimal performance it is suggested to use identical hard drives.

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

This Software RAID module is based on GEOM Stripe.

For more Information see:

**FreeBSD Manualpage:**

- <div class="li">

  <a href="http://www.freebsd.org/cgi/man.cgi?query=geom&amp;sektion=8&amp;apropos=0&amp;manpath=FreeBSD+9.0-RELEASE" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=geom&amp;sektion=8&amp;apropos=0&amp;manpath=FreeBSD+9.0-RELEASE">geom</a> - universal control utility for GEOM classes

  </div>

- <div class="li">

  <a href="http://www.freebsd.org/cgi/man.cgi?query=gstripe&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+9.0-RELEASE&amp;format=html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=gstripe&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+9.0-RELEASE&amp;format=html">gstripe</a> - control utility for striped devices

  </div>

**FreeBSD Handbook**

- <div class="li">

  <a href="http://www.freebsd.org/doc/en/books/handbook/geom.html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/doc/en/books/handbook/geom.html">GEOM: Modular Disk Transformation Framework</a>

  </div>

- <div class="li">

  <a href="http://www.freebsd.org/doc/en/books/handbook/geom-striping.html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/doc/en/books/handbook/geom-striping.html">RAID0 - Striping</a>

  </div>

</div>

## Disks \| Software RAID \| RAID0 \| Management

<div class="level2">

This menu gives you an overview about existing RAID0 stripes. The example below shows an already configured and running RAID0 out of 2x 160GB disk.

![documentation setup and user guide disk software raid0 management](assets/wiki/documentation_setup_and_user_guide_disk_software_raid0_management.png)

</div>

## Disks\|Software RAID\|RAID0\|Add

<div class="level2">

This menu is for selecting which drives you want to use to create a RAID0.\
In this example the RAID0 shown above will be created.

***Raid name***

Select a name for your RAID array. This name will be shown on different places in the WebUI. ( example: [Disks|Format](https://www.xigmanas.com/wiki/doku.php?id=wiki:documentation_setup_and_user_guide_disks_format) )

***Type***

Shows the type of RAID you are currently creating.

***Provider***

Here you can select the disks you want to use.

***Initialize***

Check this box to create and initialize your RAID0.

------------------------------------------------------------------------

After “Applying” on **Disks \| Software RAID \| RAID0 \| Management** your RAID0 should be shown as “UP”. After [Formating](../disks_management/index.md) and [Mounting](https://www.xigmanas.com/wiki/doku.php?id=documentation:setup_and_user_guide:documentation_setup_and_user_guide#disks_mount_point_management) your RAID is ready to use.

![documentation setup and user guide disk software raid0 management add](assets/wiki/documentation_setup_and_user_guide_disk_software_raid0_management_add.png)

</div>

</div>
