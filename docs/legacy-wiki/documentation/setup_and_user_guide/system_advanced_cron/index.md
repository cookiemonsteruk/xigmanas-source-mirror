<div class="dokuwiki export">

# System Advanced Cron

<div class="level1">

On unix-like operating systems the time-based scheduler is called “Cron”.

With Cron your XigmaNAS server can run a command or scripts at a given time. A scheduled command or script is called a “Cron Job”. “Cron Jobs” are run at fixed intervals like daily, weekly, monthly or once a year.

![system advanced cron](assets/documentation/webgui_interface_and_setup/system_advanced_cron.png)

Click on the ![basic.add](assets/documentation/webgui_interface_and_setup/basic.add.png) icon to create a new Cron Job.

Click on the ![basic.edit](assets/documentation/webgui_interface_and_setup/basic.edit.png) icon to manage an existing Cron Job

\
![system advanced cron add](assets/documentation/webgui_interface_and_setup/system_advanced_cron_add.png)

The screen-shot above should give you an example. The screen-shot shows how to add a “Cron Job” which is running every Sunday night at 3:00. This useless job does a read-only filesystemcheck on /dev/ada0 and appends the result to /mnt/data/fsck-log.

Following Parameters are needed.

- <div class="li">

  **Command** - Command to execute.

  </div>

- <div class="li">

  **Who** - Select the user who should run this command.

  </div>

- <div class="li">

  **Description** - Enter a description for your reference.

  </div>

- <div class="li">

  **Schedule time** - Select the interval for the command.

  </div>

<!-- -->

- <div class="li">

  Click the “**ENABLE**” box in the upper right corner to disable or enable the service as desired.

  </div>

- <div class="li">

  Click the “**Add**” Button to save your newly created “Cron Job”.

  </div>

- <div class="li">

  Click the “**Save**” Button to save changes made to an existing Cron Job.

  </div>

- <div class="li">

  Click the “**Run Now**” Button to immediately run the “Cron Job”. A message will appear just below the Menu Tabs to indicate success or failure.

  </div>

- <div class="li">

  Click the “**Cancel**” Button to discard all changes.

  </div>

<div class="plugin_note noteclassic">

You will find in WebGUI several Cron Jobs used pages.

- <div class="li">

  System \> Shutdown \> Scheduled

  </div>

- <div class="li">

  System \> reboot \> Scheduled

  </div>

- <div class="li">

  System \> Advanced \> Email Reports Setup

  </div>

- <div class="li">

  Services \> Rsync \> Local \> Add

  </div>

- <div class="li">

  Disks \> ZFS \> Snapshots \> Auto Snapshot

  </div>

</div>

</div>

</div>
