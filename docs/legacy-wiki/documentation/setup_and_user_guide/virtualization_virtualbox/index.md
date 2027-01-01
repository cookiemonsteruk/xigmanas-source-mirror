<div class="dokuwiki export">

# Virtualization\|VirtualBox

<div class="level1">

VirtualBox was introduced on 10.2.0.2.1870 and later versions.

<div class="plugin_note noteimportant">

Important - From 10.3.0.3 series onwards only x64 versions can be used.

</div>

\

**Enable VirtualBox:** You can access the page from Virtualization \> VirtualBox menu.

![virtualization virtualbox](assets/documentation/setup_and_user_guide/virtualization_virtualbox.png)

Now I have enabled the service and have set the proper home directory for VirtualBox where it will store all its virtual machines/database files, the weblinks to phpVirtualbox and noVNC did became available. See picture below:

![virtualization virtualbox enabled](assets/documentation/setup_and_user_guide/virtualization_virtualbox_enabled.png)

Now open the weblink to phpvirtualbox and login so that we can prepare the noVNC logon for the virtual machine we installed.

<div class="plugin_note noteimportant">

Note: phpVitualBox's default user is admin, default password is admin. Do not forget to change passwords!

</div>

\
**Login phpvirtualbox:**

![phpvirtualbox login](assets/documentation/setup_and_user_guide/phpvirtualbox_login.png)

**Change default phpvirtualbox login password:** Select File and Change password from the menu.

![phpvirtualbox password-change](assets/documentation/setup_and_user_guide/phpvirtualbox_password-change.png)

**New phpvirtualbox login password:** Now we set new password for the login.

![phpvirtualbox password-change2](assets/documentation/setup_and_user_guide/phpvirtualbox_password-change2.png)

**Configure VNC port on VM setting:** After you have made/installed a virtual machine you need to prepare settings on the vm for noVNC login. You need to set the VNC port and it's password proper set before noVNC login can work!.

**Here in this example below I edit a FreeBSD 10.3 32-bits VM for noVNC login:**

![phpvirtualbox vm setings](assets/documentation/setup_and_user_guide/phpvirtualbox_vm_setings.png)

![virtualbox vm novnc settings](assets/documentation/setup_and_user_guide/virtualbox_vm_novnc_settings.png)

<div class="plugin_note noteimportant">

Important - If you have multiple VMs, you need different port on the VMs. VitualBox Open Source Edition have no RDP support. VNC on VirtualBox only supports US keyboard layout.

</div>

\

**Use builtin noVNC (Browser based VNC Client):**

You can control VM by phpVirtualBox and VNC client like TightVNC see <a href="https://www.tightvnc.com/" class="urlextern" rel="ugc nofollow" title="https://www.tightvnc.com/">https://www.tightvnc.com/</a>.

\*noVNC is currently broken and removed from XigmaNAS builds, please ignore below.

You can open the noVNC page from the link:

![phpvirtualbox vm settings 1](assets/documentation/setup_and_user_guide/phpvirtualbox_vm_settings_1.png) Here you see also the noVNC login link you can use from bottom on the index.php ![virtualization novnc link](assets/documentation/setup_and_user_guide/virtualization_novnc_link.png)

Enter the password configured by above step at the password field:

![virtualbox vm novnc login](assets/documentation/setup_and_user_guide/virtualbox_vm_novnc_login.png)

Here we see a Running FreeBSD 10.3 32-bits in VirtualBox on the XigmaNAS server managed with noVNC in this case:

![virtualbox vm novnc login freebsd](assets/documentation/setup_and_user_guide/virtualbox_vm_novnc_login_freebsd.png)

**Guest Additions**

Use the link to download the corresponding Guest Additions CD. for version 6.1.18 you need to download from the 6.1.18.

<a href="http://download.virtualbox.org/virtualbox/" class="urlextern" rel="ugc nofollow" title="http://download.virtualbox.org/virtualbox/">External Link</a>

Tip! It doesn't have an option to auto start VMs yet so you can add this to the PostInit.

sudo -H -b -u vboxusers /usr/local/lib/virtualbox/VBoxHeadless --startvm vmname

</div>

</div>
