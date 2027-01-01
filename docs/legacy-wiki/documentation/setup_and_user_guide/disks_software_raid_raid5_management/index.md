<div class="dokuwiki export">

# Disks\|Software RAID\|RAID5

<div class="level1">

<div class="plugin_note noteimportant">

The option to create a GEOM RAID5 has been removed from the WebGUI. We encourage users to use ZFS RAIDZ1 (or better) instead.

</div>

This menu is for creating a Software RAID5. RAID5 provides a good redundancy while keeping costs low.

If one drive fails all data are still accessible. After replacing the failed drive the RAID5 has to rebuild to provide redundancy.

<div class="plugin_note noteimportant">

Important - RAID does not make a backup of your data redundant. Even if you create a RAID array, you should back up your data regularly and save it a different location.

</div>

The minimum requirement are 3 drives of same size.

<div class="plugin_note noteclassic">

For optimal performance it is suggested to use identical hard drives.

This means:

- <div class="li">

  same Manufacturer

  </div>

- <div class="li">

  same Speed

  </div>

- <div class="li">

  same Size

  </div>

Though, to increase data safety, it is sometimes a good idea to use drives from different production dates to help avoid having multiple drives from a bad batch fail at once or in close interval.

</div>

This Software RAID module is based on <a href="https://en.wikipedia.org/wiki/Geom_raid5" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/Geom_raid5">Geom_raid5</a>.

For more Information see:

**FreeBSD Manualpage:**

- <div class="li">

  <a href="http://www.freebsd.org/cgi/man.cgi?query=geom&amp;sektion=8&amp;apropos=0&amp;manpath=FreeBSD+9.0-RELEASE" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=geom&amp;sektion=8&amp;apropos=0&amp;manpath=FreeBSD+9.0-RELEASE">geom</a> - universal control utility for GEOM classes

  </div>

</div>

## Disks \| Software RAID \| RAID5 \| Management

<div class="level2">

This menu gives you and overview about existing RAID5 arrays. The example below shows an already configured and running RAID5 out of 3x 50GB disk.

![documentation setup and user guide disk software raid5 management](assets/wiki/documentation_setup_and_user_guide_disk_software_raid5_management.png)

</div>

## Disks\|Software RAID\|RAID5\|Add

<div class="level2">

This menu is for selecting which drives do you want to use to create a RAID5.\
In this example the RAID5 shown above will be created.

***Raid name***

Select a name for your RAID array. This name will be shown on different places in the WebUI. ( example: [Disks|Format](../disks_format/index.md) )

***Type***

Shows the type of RAID you are currently creating.

- <div class="li">

  RAID 5 (rotated block-interleaved parity)

  </div>

***Provider***

Here you can select the disks you want to use.

***Initialize***

Check this box to create and initialize your RAID.

------------------------------------------------------------------------

After “Applying” on **Disks \| Software RAID \| RAID5 \| Management** your RAID5 should be shown as “REBUILDING”. Depending on the size of the drives this could take several hours.

When Status change to “COMPLETE” your drive should be ready to use.

The next steps are usually:

1.  <div class="li">

    [Format the the RAID](../disks_management/index.md)

    </div>

2.  <div class="li">

    [and Mount it](https://www.xigmanas.com/wiki/doku.php?id=documentation:setup_and_user_guide#disks_mount_point_management)

    </div>

</div>

</div>
