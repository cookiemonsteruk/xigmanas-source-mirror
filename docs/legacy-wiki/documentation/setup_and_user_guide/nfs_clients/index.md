<div class="dokuwiki export">

# NAS4free - NFS Client Configuration

<div class="level1">

</div>

## Introduction

<div class="level2">

NFS (<a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Network_File_System_%2528protocol%2529" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Network_File_System_%2528protocol%2529">Network File System</a>) allows you to 'share' a directory located on one networked computer with other computers/devices on that network. The computer 'sharing' the directory is called the server, and the computers or devices connecting to that server are called clients. The clients 'mount' the shared directory, and the shared directory becomes part of their own directory structure.

NFS is perfect for a NAS (Networked Attached Storage) deployment in a Linux/Unix environment. It is a native Linux/Unix protocol as opposed to Samba which uses the <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/CIFS" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/CIFS">CIFS/SMB protocol</a> developed by Microsoft. The Apple <span class="abbr" title="Operating System">OS</span> has good support for NFS. Windows 7 has some support for NFS.

NFS is perhaps best for more 'permanent' network mounted directories such as /home directories or regularly accessed shared resources. If you want a network share that guest users can easily connect to, Samba is more suited. This is because tools exist more readily across operating systems to temporarily mount and detach from Samba shares.

Before deploying NFS you should be familiar with:

- <div class="li">

  Linux file and directory permissions

  </div>

- <div class="li">

  Mounting and detaching (unmounting) filesystems

  </div>

Open a Terminal (Console) and understand these commands:

- <div class="li">

  man mount

  </div>

- <div class="li">

  man umount

  </div>

- <div class="li">

  man chown

  </div>

- <div class="li">

  man chmod

  </div>

</div>

### INSTALL NAS4free if it isn't already installed.

<div class="level3">

See – [SUG Section 2.3-Installing NAS4free on disk](https://www.xigmanas.com/wiki/doku.php?id=documentation:setup_and_user_guide:installing_nas4free_on_disk).

Or you may run it from the CDROM as required for testing.

See – [SUG Section 2.2-Using NAS4free with the CDROM and a removable disk (LiveCD mode)](https://www.xigmanas.com/wiki/doku.php?id=documentation:setup_and_user_guide:using_nas4free_with_the_cdrom_and_a_removable_disk_livecd_mode).

</div>

## SERVER Configuration

<div class="level2">

![documentation setup and user guide services nfs](assets/wiki/documentation_setup_and_user_guide_services_nfs.png)

Enable NFS, then select “**Save and Restart**”. See – [SUG Section 6.5-NFS](../nfs/index.md).

![documentation setup and user guide services nfs shares](assets/wiki/documentation_setup_and_user_guide_services_nfs_shares.png)

Configure the Shares. See – [SUG Section 6.5.1-Services NFS Shares](../nfs/index.md).

</div>

### Verify Connection to Server

<div class="level3">

Connect your Client to the Network, and use <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping">PING</a> to verify that you can reach the Server's IP Address. You can also try to open the NAS4free WebGUI, if you are successful then you have a working connection.

</div>

## CLIENT Installation & Configuration

<div class="level2">

</div>

### CLIENT Required Software Install:

<div class="level3">

For Ubuntu you will need to install these packages to mount NFS shares:

<span class="kw2">sudo</span> <span class="kw2">apt-get install</span> nfs-common portmap

When configuring portmap **DO NOT** bind loopback. If you do, you can either edit /etc/default/portmap by hand or run:

<span class="kw2">sudo</span> dpkg-reconfigure portmap\
<span class="kw2">sudo</span> <span class="sy0">/</span>etc<span class="sy0">/</span>init.d<span class="sy0">/</span>portmap restart

</div>

### CREATE DIRECTORY to MOUNT NFS Shares on CLIENT:

<div class="level3">

<span class="kw3">cd</span> <span class="sy0">/</span>\
<span class="kw3">cd</span> <span class="sy0">/</span>mnt\
<span class="kw2">sudo</span> <span class="kw2">mkdir</span> nas4free\
<span class="kw2">ls</span> <span class="re5">-alt</span>

</div>

### MOUNT your NFS shares:

<div class="level3">

<span class="co0">\# EXAMPLE: sudo mount Your_IP_Address:/path/to/share /path/on/client</span>\
<span class="kw2">sudo</span> <span class="kw2">mount</span> 192.168.1.250:<span class="sy0">/</span>mnt<span class="sy0">/</span>mysata <span class="sy0">/</span>mnt<span class="sy0">/</span>nas4free\
 \
 \
<span class="co0">\# EXAMPLE: sudo mount server.mydomain.com:/files to /files</span>\
<span class="kw2">sudo</span> <span class="kw2">mount</span> NAS4free:<span class="sy0">/</span>mnt<span class="sy0">/</span>files <span class="sy0">/</span>mnt<span class="sy0">/</span>files

To have it auto mount on the Client on each bootup:

<span class="kw2">sudo</span> <span class="kw2">nano</span> <span class="sy0">/</span>etc<span class="sy0">/</span>fstab

Then, at the end of that file, put in the following:

192.168.1.250:<span class="sy0">/</span>mnt<span class="sy0">/</span>Share <span class="sy0">/</span>mnt<span class="sy0">/</span>nas4free nfs auto,defaults <span class="nu0">0</span> <span class="nu0">0</span>

You may have to restart the services to see the mount:

<span class="kw2">sudo</span> <span class="sy0">/</span>etc<span class="sy0">/</span>init.d<span class="sy0">/</span>portmap restart\
<span class="kw2">sudo</span> <span class="sy0">/</span>etc<span class="sy0">/</span>init.d<span class="sy0">/</span>nfs-common restart

If you have a firewall you need to make sure ports 32771, 111 and 2049 are open.

</div>

### When finished – UMOUNT your NFS Shares, and disconnect from the Server:

<div class="level3">

<span class="kw2">sudo</span> <span class="kw2">umount</span> <span class="sy0">/</span>mnt<span class="sy0">/</span>nas4free

Ubuntu References:

- <div class="li">

  <a href="http://ubuntuforums.org/showthread.php?t=249889&amp;highlight=NFS+file+sharing" class="urlextern" rel="ugc nofollow" title="http://ubuntuforums.org/showthread.php?t=249889&amp;highlight=NFS+file+sharing">HOWTO: NFS Server/Client</a>

  </div>

- <div class="li">

  <a href="https://help.ubuntu.com/community/SettingUpNFSHowTo" class="urlextern" rel="ugc nofollow" title="https://help.ubuntu.com/community/SettingUpNFSHowTo">SettingUpNFSHowTo</a>

  </div>

- <div class="li">

  <a href="https://help.ubuntu.com/8.04/serverguide/C/network-file-system.html" class="urlextern" rel="ugc nofollow" title="https://help.ubuntu.com/8.04/serverguide/C/network-file-system.html">Network File System (NFS)</a>

  </div>

- <div class="li">

  <a href="http://www.cyberciti.biz/tips/ubuntu-linux-nfs-client-configuration-to-mount-nfs-share.html" class="urlextern" rel="ugc nofollow" title="http://www.cyberciti.biz/tips/ubuntu-linux-nfs-client-configuration-to-mount-nfs-share.html">Ubuntu Linux: NFS Client Configuration</a>

  </div>

</div>

## Install NFS Server Support in Ubuntu 10.04

<div class="level2">

<span class="kw2">sudo</span> <span class="kw2">apt-get install</span> nfs-kernel-server nfs-common portmap

When configuring portmap do =**NOT**= bind loopback. If you do you can either edit /etc/default/portmap by hand or run:

<span class="kw2">sudo</span> dpkg-reconfigure portmap\
<span class="kw2">sudo</span> <span class="sy0">/</span>etc<span class="sy0">/</span>init.d<span class="sy0">/</span>portmap restart

Editing the /etc/exports file is used for creating a share on the NFS server

<span class="kw2">sudo</span> <span class="kw2">vi</span> <span class="sy0">/</span>etc<span class="sy0">/</span>exports

Here are some quick examples of what you could add to your /etc/exports:

For Full Read Write Permissions allowing any computer from 192.168.1.1 through 192.168.1.255:

<span class="sy0">/</span>files 192.168.1.0<span class="sy0">/</span><span class="nu0">24</span><span class="br0">(</span>rw,no_root_squash,async<span class="br0">)</span>

Or for Read Only from a single machine:

<span class="sy0">/</span>files 192.168.1.2 <span class="br0">(</span>ro,async<span class="br0">)</span>

save this file and then in a terminal type:

<span class="kw2">sudo</span> exportfs <span class="re5">-a</span>\
<span class="kw2">sudo</span> <span class="sy0">/</span>etc<span class="sy0">/</span>init.d<span class="sy0">/</span>nfs-kernel-server restart\
<span class="kw2">sudo</span> <span class="sy0">/</span>etc<span class="sy0">/</span>init.d<span class="sy0">/</span>nfs-common restart

Mounting at boot using /etc/fstab: Invoke the text editor using your favorite editor, or execute the following in a terminal:

gksudo gedit <span class="sy0">/</span>etc<span class="sy0">/</span>fstab

In this example my /etc/fstab was like this:

server.mydomain.com:<span class="sy0">/</span>files <span class="sy0">/</span>files nfs <span class="re2">rsize</span>=<span class="nu0">8192</span>,<span class="re2">wsize</span>=<span class="nu0">8192</span>,<span class="re2">timeo</span>=<span class="nu0">14</span>,intr

You could copy and paste my line, and change “servername.mydomain.com:/files”, and “/files” to match your server name:share name, and the name of the mount point you created.

<div class="plugin_note notewarning">

Warning - It is a good idea to test this before a reboot in case a mistake was made. Type the following in a terminal, and the mount point /files will be mounted from the server:

<span class="kw2">mount</span> <span class="sy0">/</span>files

</div>

For more in-depth information about NFS you can read the <a href="http://tldp.org/HOWTO/NFS-HOWTO/index.html" class="urlextern" rel="ugc nofollow" title="http://tldp.org/HOWTO/NFS-HOWTO/index.html">TLPD NFS How To</a>.

</div>

</div>
