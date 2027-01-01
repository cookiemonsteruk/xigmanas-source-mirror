<div class="dokuwiki export">

# SSH

<div class="level1">

SSH (Secure Shell) permits an alternate and highly secure form of <span class="abbr" title="File Transfer Protocol">FTP</span> access to the XigmaNAS server. SSH is enabled via the Services/SSH page.\*

It will permit the use of:

- <div class="li">

  SFTP file transfer

  </div>

- <div class="li">

  SCP File transfer

  </div>

- <div class="li">

  SSH access and remote commands execution.

  </div>

Click the Enable check box, and click Save for a simple Read only default SSH implementation. Modify the SSH settings if required.

![services ssh](assets/documentation/webgui_interface_and_setup/services_ssh.png)

<div class="plugin_note noteclassic">

If you enable the option “Permit root login”, the root password is the same as the WebGUI password but the login name is always “root”

</div>

Using <a href="https://sourceforge.net/projects/winscp/" class="urlextern" rel="ugc nofollow" title="https://sourceforge.net/projects/winscp/">WinSCP</a>

Once SSH is configured, login via SSH is enabled, and you can use SCP protocol for file transfer Here is an example with WinSCP:

![documentation setup and user guide services.ssh.winscp](assets/wiki/documentation_setup_and_user_guide_services.ssh.winscp.png)

Using <a href="https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html" class="urlextern" rel="ugc nofollow" title="https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html">Putty</a>

If your user settings are configured with the ‘full shell’ option, you can connect with a SSH client to a remote terminal on XigmaNAS: here is an example PuTTY interface shown below.

![services ssh putty](assets/documentation/webgui_interface_and_setup/services_ssh_putty.png)

For a console mode to XigmaNAS, the SSH access is preferred over direct screen/keyboard method: The system PATH is more complete with an SSH access

</div>

</div>
