<div class="dokuwiki export">

# Software RAID

<div class="level1">

<div class="plugin_note notewarning">

If your hardware has enough ram to use ZFS, then you should be using ZFS, and not any other form of software or hardware RAID. Software and hardware RAID DO NOT provide the kind of robust data protection that ZFS redundancy and checksums provide. ZFS checksums are done at the block level and can detect and repair bitrot transparently. Software and hardware RAID DO NOT provide these block-level protections. Software and hardware RAID will ignorantly pass corrupted data to the system AND there is no mechanism for the system to respond with, “This data is corrupt. Please consult some other part of the RAID.”

You can use software or hardware RAID if you want. But, you have been warned.

</div>

XigmaNAS supports Software JBOD, RAID 0, 1 and 5 configurations as well as Hardware RAID. This section describes configuring Software RAID 5. The process is virtually identical for all the others with the exception of using geom. Vinum (unstable).

Here is the FreeBSD module name and equivalent:

- <div class="li">

  JBOD: Geom concat

  </div>

- <div class="li">

  RAID 0: Geom stripe

  </div>

- <div class="li">

  RAID 1: Geom mirror

  </div>

- <div class="li">

  RAID 5: Geom RAID5 (Thanks to Arne for developing this non-official FreeBSD module!!)

  </div>

All disks must be the same size for all RAID types with the exception of JBOD and Geom RAID5 (it will be based on the smallest disk).

<div class="plugin_note noteimportant">

Important - RAID does not equal backup. Even if you create a RAID array you must still keep another copy of your data in a different location.

</div>

The XigmaNAS team recommends configuring each of the RAID Disks as standalone Storage Disks first to ensure they are fully functional and supported under XigmaNAS. Once confirmed, remove any of the mount points and Disks for the RAID drives to ensure a clean start. The following description assumes that the drives have been confirmed as functional.

The High-Level process flow for configuring a simple RAID array is:

1.  <div class="li">

    Add Disks

    </div>

2.  <div class="li">

    Format Disks for “Software RAID”

    </div>

3.  <div class="li">

    Create the RAID array using the previously formatted for “Software RAID”

    </div>

4.  <div class="li">

    Format the newly created RAID array in UFS filesystem

    </div>

5.  <div class="li">

    Add Mount Point

    </div>

6.  <div class="li">

    Enable Services (CIFS, <span class="abbr" title="File Transfer Protocol">FTP</span>, etc.)

    </div>

7.  <div class="li">

    For CIFS you have to create *share*.

    </div>

<div class="plugin_note noteclassic">

**To remove a RAID array, remove the mount point first and delete the RAID.**

</div>

</div>

## Add the Disks

<div class="level2">

Follow the Add Disk process as described above to add each of the Disks to be used in a RAID array. In the example below, I have added 4 identically sized hard drives.

![documentation setup and user guide disk.raid.add](assets/wiki/documentation_setup_and_user_guide_disk.raid.add.png)

Ensure the drives are in an ONLINE status.

<div class="plugin_note noteclassic">

You cannot use the 2nd partition of a XigmaNAS boot drive as a part of a RAID array. Only whole disks can be used to form a RAID array.

</div>

</div>

## Prepare (format) the disks

<div class="level2">

Open the *Disk:Format* TAB, select each of the Disks in turn and ensure the *File system* is changed to *Software RAID*, click the *Format Disk* button and confirm your action.

![documentation setup and user guide disk.raid.format](assets/wiki/documentation_setup_and_user_guide_disk.raid.format.png)

Repeat for all Disks to be used in the RAID array.

The result should be for example:

Erasing MBR and all partitions:\
Creating one partition:\
\*\*\*\*\*\*\* Working on device /dev/ad1 \*\*\*\*\*\*\*\
Initializing partition:\
Destroying old GMIRROR information:\
Done!

</div>

## Create the Software RAID array

<div class="level2">

Open the *Disks/Software RAID* page and choose your Software RAID type.

For our example, we select ‘Geom RAID5’:

![raid5-manage](assets/wiki/raid5-manage.png)

Click the ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.png) icon on the right-hand side to Add a new RAID 5.

Enter a RAID name for the RAID.

Click and select each of the drives to be used in this RAID array.

![documentation setup and user guide disk.raid.graid5.add](assets/wiki/documentation_setup_and_user_guide_disk.raid.graid5.add.png)

<div class="plugin_note noteclassic">

Drives will not appear here unless they have previously been formatted as Software RAID

</div>

Click the *Add* button and when prompted, click the Apply Changes button.

![documentation setup and user guide disk.raid.graid5.list](assets/wiki/documentation_setup_and_user_guide_disk.raid.graid5.list.png)

Creating a RAID 5 array can take a long time:

**But you can use your raid during the building process! (even if it’s in ‘REBUILDING state).**

The status field will not immediately update.

</div>

## Format the software RAID array

<div class="level2">

When the Status is up or rebuilding, then the RAID array must be formatted.

Open the *Disk:Format* menu and choose the newly created RAID array:

![documentation setup and user guide disk.format.graid5](assets/wiki/documentation_setup_and_user_guide_disk.format.graid5.png)

Leave the Type as UFS (GPT and Soft Update), click the Format Disk button and confirm.

A display similar to this should be output (example when the RAID 5 was in state ‘rebuilding’):

![documentation setup and user guide disk.graid5.format.detail](assets/wiki/documentation_setup_and_user_guide_disk.graid5.format.detail.jpg)

(You should have lot’s of more line as this example! On this example the drive was a small 200MB)

</div>

## Create the mount point

<div class="level2">

Once the RAID array is formatted, all that is left is to mount the array. Open the Disk/Mount Point page and click the ![wiki:documentation_setup_and_user_guide_basic.add.png](assets/wiki/documentation_setup_and_user_guide_basic.add.png) icon on the right-hand side.

![documentation setup and user guide disk.graid5.mount.add](assets/wiki/documentation_setup_and_user_guide_disk.graid5.mount.add.png)

From the *Disk* drop-down, select the RAID disk. The *RAID name* you previously configured is visible.

Change the *Partition* to *EFI – GPT*

Enter a useful *Share name* and click the Add button.

The *Status* should display as *configuring*, and then click the *Apply Changes* button and the *Status* should update to *UP*.

![documentation setup and user guide disk.graid5.mount.up](assets/wiki/documentation_setup_and_user_guide_disk.graid5.mount.up.png)

Your Geom RAID5 array is now ready for use. If you have already enabled CIFS, <span class="abbr" title="File Transfer Protocol">FTP</span> or NFS, then the array, with the defined Share name, will be visible across your network.

</div>

## Software RAID array status

<div class="level2">

You can verify the status of your RAID array from:

- <div class="li">

  *Status/Disks* page and select the *Information* Tab

  </div>

- <div class="li">

  *Disks/Software RAID/geom used* page and select the *Information* Tab.

  </div>

A healthy RAID array will show all the State: values as UP or COMPLETE.

<div class="plugin_note noteimportant">

RAID 1 and RAID 5 arrays may take some time to synchronize completely, be patient and monitor the status of the RAID synchronization by continuing to refresh the Information page.

</div>

</div>

## Replacing a failed hard drive on a gmirror array

<div class="level2">

<div class="plugin_note noteclassic">

Note - Supplemental step by step instructions for removing / replacing failed drives in SoftRAID1 and SoftRAID 5 arrays are available in FAQs:

- <div class="li">

  [How do I remove / replace a disk in a SoftRAID1 array ?](https://www.xigmanas.com/wiki/doku.php?id=faq:0059)

  </div>

- <div class="li">

  [How do I remove / replace a disk in a SoftRAID5 array ?](https://www.xigmanas.com/wiki/doku.php?id=faq:0058)

  </div>

</div>

In the case of a failure on one hard drive, your RAID array is in the ‘DEGRADED’ state:

Here is an example with the RAID 1 array named “mirroire” in “DEGRADED” state with a missing hard drive:

![documentation setup and user guide disk.gmirror.degraded](assets/wiki/documentation_setup_and_user_guide_disk.gmirror.degraded.png)

And we can check that the disk is missing in the Disk/Management page:

![documentation setup and user guide disk.gmirror.missing](assets/wiki/documentation_setup_and_user_guide_disk.gmirror.missing.png)

We can see that in our example, the disk da1 is missing.

</div>

### First Step

<div class="level3">

For replacing this disk: Stop XigmaNAS and replace this disk with a new one (in the same place on the ATA or SCSI channel). And restart XigmaNAS.

After restarting XigmaNAS, the Disk/Management should display it back (ONLINE if it’s the same, or CHANGED if it’s a different disk).

The Software RAID 1 status is still ‘DEGRADED’, we must add this new disk:

</div>

### Second Step

<div class="level3">

Open the *Disk/Software RAID/Geom mirror/Tools* page and select your DEGRADED RAID array and *action “forget”* (The Disk field is not used on this first action).

![documentation setup and user guide disk.gmirror.forget](assets/wiki/documentation_setup_and_user_guide_disk.gmirror.forget.png)

</div>

### Third Step

<div class="level3">

Still on this *Disk/Software RAID/Geom mirror/Tools* page, re-select your DEGRADED RAID array, the select the newly replaced Disk, and choose *action “insert”*:

![documentation setup and user guide disk.gmirror.insert](assets/wiki/documentation_setup_and_user_guide_disk.gmirror.insert.png)

You can now check your RAID status (Disk/Software RAID/Geom mirror): It should be ‘REBUILDING” or “COMPLETE” (the time needed for rebuilding depend of your disk size).

![documentation setup and user guide disk.gmirror.check](assets/wiki/documentation_setup_and_user_guide_disk.gmirror.check.png)

You should check the Disk/Mount Status too, as sometimes needs a remount.

</div>

## Replacing a failed hard drive on a graid5 array

<div class="level2">

In the case of a failure on one hard drive, your RAID array is in the ‘DEGRADED’ state.

Here is an example with the RAID 5 array “bigdisk” with a missing hard drive:

![documentation setup and user guide disk.graid5.degraded](assets/wiki/documentation_setup_and_user_guide_disk.graid5.degraded.png)

And the disk is missing:

![documentation setup and user guide disk.graid5.missing](assets/wiki/documentation_setup_and_user_guide_disk.graid5.missing.png)

</div>

### First Step

<div class="level3">

For replacing this disk: Stop XigmaNAS and replace this disk with a new one (in the same place on the ATA or SCSI channel). And restart XigmaNAS.

After restarting XigmaNAS, the Disk/Management should display it back (ONLINE if it’s the same, or CHANGED if it’s a different disk).

The Software RAID 5 status is still ‘DEGRADED’, we must add this new disk:

</div>

### Second Step

<div class="level3">

Open the Disk/Software RAID/Geom Raid5/Tools page and select your DEGRADED RAID array, the replaced Disk name and action “insert”.

![documentation setup and user guide disk.graid5.insert](assets/wiki/documentation_setup_and_user_guide_disk.graid5.insert.png)

You can now check your RAID status (Disk/Software RAID/Geom raid5): It should be ‘REBUILDING” or “COMPLETE” (the time needed for rebuilding depends on your disk size).

![documentation setup and user guide disk.graid5.status](assets/wiki/documentation_setup_and_user_guide_disk.graid5.status.png)

You should check the Disk/Mount Status too, as sometimes needs a remount.

</div>

## Software RAID configuration with geom vinum

<div class="level2">

Geom Vinum is all in one module permits you to create a software RAID 0,1 and 5 arrays. But, for the moment the XigmaNAS team doesn’t recommend you to use it because too many users have met with problems using the RAID 5 option of this tool.

</div>

## Complex Software RAID combinations (RAID 1+0, 5+0, etc..)

<div class="level2">

XigmaNAS permits you to create advanced Software RAID combinations, for example:

- <div class="li">

  RAID 1+0: Permits you to create a RAID 0 array using RAID 1 arrays

  </div>

- <div class="li">

  RAID 5+0: Permits you to create a RAID 0 array using RAID 5 arrays

  </div>

- <div class="li">

  RAID X + Y: Permits you to create a RAID Y array using RAID X arrays

  </div>

The High-Level process flow for configuring a complex RAID X + Y array is:

1.  <div class="li">

    Add the Disks (4 disks minimum for a RAID 1+0, 6 disks for a RAID 5+0)

    </div>

2.  <div class="li">

    Format Disks for “Software RAID”

    </div>

3.  <div class="li">

    Create the RAID X arrays using the previously formatted for “Software RAID”

    </div>

4.  <div class="li">

    Format the newly created RAID X arrays for “Software RAID”

    </div>

5.  <div class="li">

    Create the RAID Y array using the previously RAID X arrays formatted for “Software RAID”

    </div>

6.  <div class="li">

    Add Mount Point

    </div>

7.  <div class="li">

    Enable Services (CIFS, <span class="abbr" title="File Transfer Protocol">FTP</span>, etc.)

    </div>

</div>

</div>
