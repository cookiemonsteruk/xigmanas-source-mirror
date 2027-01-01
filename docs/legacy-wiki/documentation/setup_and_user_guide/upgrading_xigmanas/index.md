<div class="dokuwiki export">

# Upgrade Advice

<div class="level2">

Before performing an upgrade, visit System\|Backup/Restore to make a backup of your configuration file.

<div class="plugin_note noteimportant">

DO NOT use the embedded webgui firmware upgrade if your XigmaNAS server has less than 512MB RAM, use livecd/usb for upgrade than.

</div>

<div class="plugin_note notewarning">

If a firmware upgrade fails (Broken Pipe or Mount/Umount related errors, etc), the only solution is to re-install from scratch. This will delete all data on the <span class="abbr" title="Operating System">OS</span> disk. This has no effect on data-only drives, just data stored on the <span class="abbr" title="Operating System">OS</span> drive.

</div>

<div class="plugin_note notewarning">

- <div class="li">

  512MB of RAM is the minimum system requirement for upgrading any Embedded version of XigmaNAS.

  </div>

- <div class="li">

  2GB of RAM or higher is recommended for a better system performance.

  </div>

- <div class="li">

  If you use ZFS than 8GB ram is the minimum system requirement for some performance.

  </div>

</div>

</div>

# Backup Configuration

<div class="level2">

1.  <div class="li">

    Navigate to the System \> Backup/Restore page\

    </div>

2.  <div class="li">

    In the “`Backup configuration`” area, click the “Download configuration” button\

    </div>

3.  <div class="li">

    When prompted by your computer, select Save, and a location on your computer to save the config file\

    </div>

<div class="plugin_note notetip">

Do not store the config file on your XigmaNAS storage drives but save it somewhere local in a safe place!

</div>

</div>

</div>
