<div class="dokuwiki export">

# Disk Encryption

<div class="level1">

<div class="plugin_note notewarning">

This feature is available but is absolutely unsupported. If you choose to use it, you cannot expect support and WILL NOT get support in trying to recover your data.

</div>

please read first: <a href="https://www.xigmanas.com/forums/viewtopic.php?f=67&amp;t=15495#p96553" class="urlextern" rel="ugc nofollow" title="https://www.xigmanas.com/forums/viewtopic.php?f=67&amp;t=15495#p96553">https://www.xigmanas.com/forums/viewtopic.php?f=67&amp;t=15495#p96553</a>

NAS4Free can encrypt your hard drive (or RAID array) using the FreeBSD geom eli module. This feature will use a hardware crypto acceleration card if supported.

Warning: Creating an encrypted disk will erase ALL data on this disk.

You should configure the WebGUI to use HTTPS protocol before using this feature: The passphrase used for encrypting your disk must be protected when you send it to the WebGUI.

The encryption layer must take place between the hard drive (or RAID array) and the filesystem. **The High-Level process flow for encrypting simple disk is:**

1.  <div class="li">

    Add Disks

    </div>

2.  <div class="li">

    Create your encrypted volume using the previously added disk : This step will automatically ‘attach’ this volume

    </div>

3.  <div class="li">

    Format this encrypted volume

    </div>

4.  <div class="li">

    Add a Mount Point using this encrypted volume

    </div>

**The High-Level process flow for encrypting software RAID array is:**

1.  <div class="li">

    Create your simple or complex RAID array (chapter 4.6) without formatting it at the end of this process.

    </div>

2.  <div class="li">

    Create your encrypted volume using the previously created software RAID array: This step will automatically ‘attach’ this volume

    </div>

3.  <div class="li">

    Format this encrypted volume

    </div>

4.  <div class="li">

    Add a Mount Point using this encrypted volume

    </div>

<div class="plugin_note noteclassic">

At each reboot of NAS4Free, the mount point using encrypted disk cannot be mount automatically: You must enter your passphrase to ‘attach’ it.

</div>

</div>

## Configure your WebGUI for using HTTPS

<div class="level2">

It’s not a mandatory step, but a highly recommended step before you create an encrypted volume: This will prevent transferring your passphrase in clear on the network.

<div class="plugin_note noteclassic">

Refer to Chapter 5.1.4 for how to change this parameter.

</div>

</div>

## Add your disk or create your software RAID array

<div class="level2">

In this example, I will use the disk ‘ad1’. After adding this disk on the disk management page:

</div>

## Create the encrypted volume

<div class="level2">

Open the Disk/Encryption page and click the ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.gif) icon on the right hand side.

![documentation setup and user guide disk.encr.add](assets/wiki/documentation_setup_and_user_guide_disk.encr.add.png)

1.  <div class="li">

    Select the newly added disk/created RAID array on the disk menu.

    </div>

2.  <div class="li">

    Choose the Encryption Algorithm

    </div>

3.  <div class="li">

    Choose a strong pass phrase

    </div>

4.  <div class="li">

    Click on “Init and encrypt disk”, and confirm

    </div>

<div class="plugin_note noteclassic">

Generating time for the encrypted volume is dependent on your disk size: It will fill your disk with random value.

</div>

You should obtain the following output:

![documentation setup and user guide disk.encrypt.running](assets/wiki/documentation_setup_and_user_guide_disk.encrypt.running.png)

Then click on ‘encryption’ menu and ‘save’:

![documentation setup and user guide disk.encrypt.list](assets/wiki/documentation_setup_and_user_guide_disk.encrypt.list.png)

</div>

## Format Encrypted disk

<div class="level2">

When the Status is ‘attached’, then the Encrypted disk must be formatted.

Open the *Disk:Format* menu and choose the newly created Encrypted disk:

![documentation setup and user guide disk.encr.format](assets/wiki/documentation_setup_and_user_guide_disk.encr.format.png)

Leave the Type as UFS (GPT and Soft Updates), click the Format Disk button and confirm.

A display similar to this should be output:

![documentation setup and user guide disk.encr.format.running](assets/wiki/documentation_setup_and_user_guide_disk.encr.format.running.png)

</div>

## Create the mount point for encrypted disk

<div class="level2">

Once the Encrypted volume is created and formatted, all that is left is to create the mount point.

Open the Disk/Mount Point page and click the ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.gif) icon on the right hand side.

![documentation setup and user guide disk.encr.mount.add](assets/wiki/documentation_setup_and_user_guide_disk.encr.mount.add.png)

From the Disk drop down, select the Encrypted disk. The Encrypted disk name you previously configured is visible.

Change the *Partition* to *EFI-GPT*

Enter a useful Share name and click the Add button.

The Status should display as configuring, and then click the Apply Changes button and the Status should update to UP:

![documentation setup and user guide disk.encr.mount.list](assets/wiki/documentation_setup_and_user_guide_disk.encr.mount.list.png)

Now you can use your encrypted disk. Try to put some files on it, and we will check the comportment after a reboot:

</div>

## Reboot for checking your passphrase

<div class="level2">

Reboot your NAS4Free server, and open the Disk/Mount Point page.

You should see an error because NAS4Free can’t mount this encrypted disk without the passphrase:

![documentation setup and user guide disk.encr.mount.error](assets/wiki/documentation_setup_and_user_guide_disk.encr.mount.error.png)

Now open the Disk/Encryption page

You should see this encrypted disk with the status ‘Not attached’:

![documentation setup and user guide disk.encr.need.pass](assets/wiki/documentation_setup_and_user_guide_disk.encr.need.pass.png)

You must enter your passphrase by opening the Disk/Encryption/Tools page:

![documentation setup and user guide disk.encr.enter.pass](assets/wiki/documentation_setup_and_user_guide_disk.encr.enter.pass.png)

Enter you Pass phrase, select command ‘attach’ and click on ‘Send Command!”

It should display:

![documentation setup and user guide disk.encr.attaching](assets/wiki/documentation_setup_and_user_guide_disk.encr.attaching.png)

Now the state of this disk should be ‘attached’:

![documentation setup and user guide disk.encr.attach.ok](assets/wiki/documentation_setup_and_user_guide_disk.encr.attach.ok.png)

And the mount point status should be ‘OK’ now:

![documentation setup and user guide disk.encr.status.ok](assets/wiki/documentation_setup_and_user_guide_disk.encr.status.ok.jpg)

</div>

</div>
