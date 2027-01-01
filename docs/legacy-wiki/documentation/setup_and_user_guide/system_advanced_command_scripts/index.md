<div class="dokuwiki export">

# System Advanced Command Scripts

<div class="level1">

Command scripts are used to execute a command

- <div class="li">

  PreInit - After initilizing the kernel

  </div>

- <div class="li">

  PostInit - After starting all services

  </div>

- <div class="li">

  Shutdown - Before shutting down XigmaNAS

  </div>

This feature is for advanced user. It isnt needed for the daily work of your XigmaNAS server.

The example on the screenshots will copy all logfiles to /mnt/data/log-date

![system advanced command scripts](assets/documentation/webgui_interface_and_setup/system_advanced_command_scripts.png)

Click on the ![basic.add](assets/documentation/webgui_interface_and_setup/basic.add.png) icon to create a new Command.

Click on the ![basic.edit](assets/documentation/webgui_interface_and_setup/basic.edit.png) icon to manage an existing Command.

![system advanced command scripts add](assets/documentation/webgui_interface_and_setup/system_advanced_command_scripts_add.png)

Other examples:

**Command:**\
fsck_ufs -y /dev/da1\
**Type:**\
Shutdown

This will do a filesystem check to the given drive before the system shutdown.

</div>

</div>
