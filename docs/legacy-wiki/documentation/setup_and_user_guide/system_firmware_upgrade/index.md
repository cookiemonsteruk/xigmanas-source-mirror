<div class="dokuwiki export">

# System Firmware Upgrade

<div class="level1">

</div>

## Upgrade Advice

<div class="level2">

- <div class="li">

  Before you do the upgrade, be sure to save a backup of your configuration file.

  </div>

- <div class="li">

  DO NOT use a embedded firmware upgrade if your XigmaNAS server has lesser than 384MB RAM.

  </div>

- <div class="li">

  If a firmware upgrade fails with “broken pipe” or mount/umount related errors, the only solution is to re-install from scratch, this will delete all data on the <span class="abbr" title="Operating System">OS</span> disk.

  </div>

<div class="plugin_note notewarning">

- <div class="li">

  512MB of RAM is the minimum system requirement for upgrading any Embedded version of XigmaNAS.

  </div>

- <div class="li">

  More RAM is recommended for a better system performance.

  </div>

</div>

</div>

## Backup Configuration

<div class="level2">

First before you flash it's smart to have a backup of the systems configuration, you can't be safe enough.

1.  <div class="li">

    Navigate to the System \> Backup/Restore page\

    </div>

2.  <div class="li">

    In the Backup configuration area, click the “Download configuration” button

    </div>

3.  <div class="li">

    When prompted by your computer, select Save, and a location on your computer to save the config file

    </div>

![system backup-restore](assets/documentation/webgui_interface_and_setup/system_backup-restore.png)

Note: Do not store the XigmaNAS config file on your server storage, keep it somewhere else safe!

![system backup-restore 2](assets/documentation/webgui_interface_and_setup/system_backup-restore_2.png)

</div>

## Performing the Embedded Upgrade

<div class="level2">

Navigate to the System: Firmware page and click the *Enable firmware upload* button.

![system firmware update](assets/documentation/webgui_interface_and_setup/system_firmware_update.png)

Click the *Browse* button (Bladeren on dutch system) and navigate to where you stored the previously downloaded .IMG.XZ file.

<div class="plugin_note noteclassic">

This is not the backup xml file you just saved; this is the .IMG file (for the embedded release) or the .TXZ file (for the full release) from the Sourceforge or XigmaNAS website. DO NOT USE the ISO file here!!!

</div>

Once the file is in the firmware image file window, click the Upgrade firmware button.

A message will indicate the upgrade installation is being performed and XigmaNAS will reboot once this is completed: “The Firmware is now being installed. XigmaNAS will reboot automatically.”

Once the reboot is completed, you can login back into the XigmaNAS WebGUI.

Note: If, for some reason you cannot connect to XigmaNAS, connect a screen to your XigmaNAS server (if not already connected) and verify the network settings using the console menu. It’s possible that with an new release, the name of your <span class="abbr" title="Local Area Network">LAN</span> card changes (FreeBSD new NIC drivers for example), of course this happens seldom if at all.

</div>

## Verify XigmaNAS configuration

<div class="level2">

The upgrade procedure may upgrade the configuration file. It should work without problem, but it is a good idea to verify your settings. Browse to several screens in your XigmaNAS and verify that items such as the network and disk configuration are still configured as you previously did configure.

</div>

</div>
