<div class="dokuwiki export">

# XigmaNAS - SSH Client Basic Configuration

<div class="level1">

**Installed Version - XigmaNAS-x64-LiveCD-9.0.0.1.43.ISO**

</div>

## Introduction

<div class="level2">

Secure Shell (<a href="http://www.openbsd.org/cgi-bin/man.cgi?query=ssh" class="urlextern" rel="ugc nofollow" title="http://www.openbsd.org/cgi-bin/man.cgi?query=ssh">SSH</a>) is a <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Network_protocol" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Network_protocol">network protocol</a> that allows data to be exchanged using a <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Secure_channel" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Secure_channel">secure channel</a> between two networked devices.

</div>

### File transfer protocols using SSH

<div class="level3">

There are multiple mechanisms for transferring files using the Secure Shell protocols.

- <div class="li">

  <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/SSH_file_transfer_protocol" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/SSH_file_transfer_protocol">SSH File Transfer Protocol</a> (SFTP), a secure alternative to <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/File_Transfer_Protocol" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/File_Transfer_Protocol">FTP</a> (not to be confused with <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/File_Transfer_Protocol#FTP_over_SSH_.28not_SFTP.29" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/File_Transfer_Protocol#FTP_over_SSH_.28not_SFTP.29">FTP over SSH</a>).

  </div>

- <div class="li">

  <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Secure_copy" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Secure_copy">Secure copy</a> (SCP), which evolved from <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Rcp_%2528Unix%2529" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Rcp_%2528Unix%2529">RCP</a> protocol over SSH.

  </div>

</div>

### What is SSH

<div class="level3">

SSH is a protocol that can be used for many applications across many platforms including UNIX, Microsoft Windows, Apple Mac and Linux. Some of the applications below may require features that are only available or compatible with specific SSH clients or servers. For example, using the SSH protocol to implement a <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/VPN" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/VPN">VPN</a> is possible, but presently only with the <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/OpenSSH" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/OpenSSH">OpenSSH</a> server and client implementation.

- <div class="li">

  For login to a shell on a remote host (replacing <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Telnet" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Telnet">Telnet</a> and <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Rlogin" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Rlogin">rlogin</a>).

  </div>

<!-- -->

- <div class="li">

  For executing a single command on a remote host (replacing <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Remote_shell" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Remote_shell">rsh</a>).

  </div>

<!-- -->

- <div class="li">

  secure file transfer.

  </div>

<!-- -->

- <div class="li">

  In combination with <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Rsync" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Rsync">rsync</a> to backup, copy and mirror files efficiently and securely.

  </div>

<!-- -->

- <div class="li">

  For <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Port_forwarding" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Port_forwarding">forwarding</a> or <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Tunneling_protocol" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Tunneling_protocol">tunneling</a> a port (not to be confused with a VPN which <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/VPN#Routing" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/VPN#Routing">routes</a> packets between different networks or <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/VPN#OSI_Layer_1_services" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/VPN#OSI_Layer_1_services">bridges</a> two <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Broadcast_domain" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Broadcast_domain">broadcast domains</a> into one.).

  </div>

<!-- -->

- <div class="li">

  For using as a full-fledged encrypted VPN. Note that only <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/OpenSSH" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/OpenSSH">OpenSSH</a> server and client supports this feature.

  </div>

<!-- -->

- <div class="li">

  For forwarding <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/X_Window_System" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/X_Window_System">X</a> from a remote <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Host_%2528network%2529" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Host_%2528network%2529">host</a> (possible through multiple intermediate hosts).

  </div>

<!-- -->

- <div class="li">

  For browsing the web through an encrypted proxy connection with SSH clients that support the <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/SOCKS" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/SOCKS">SOCKS protocol</a>.

  </div>

<!-- -->

- <div class="li">

  For securely mounting a directory on a remote server as a <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/File_system" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/File_system">filesystem</a> on a local computer using <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/SSHFS" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/SSHFS">SSHFS</a>.

  </div>

<!-- -->

- <div class="li">

  For automated remote monitoring and management of servers through one or more of the mechanisms as discussed above.

  </div>

<!-- -->

- <div class="li">

  For secure collaboration of multiple SSH shell channel users where session transfer, swap, sharing, and recovery of disconnected sessions is possible.

  </div>

</div>

## Prerequisites

<div class="level2">

Before deploying SSH you should be familiar with:

- <div class="li">

  Linux file and directory permissions.

  </div>

- <div class="li">

  Mounting and detaching (unmounting) filesystems.

  </div>

- <div class="li">

  Changing File Permissions and File Ownership.

  </div>

Open a Terminal (Console, CLI) on your client PC and make sure you understand these commands:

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

- <div class="li">

  man ssh

  </div>

You can also look them up on <a href="http://www.freebsd.org/cgi/man.cgi" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi">FreeBSD.org's Man Pages</a>.

</div>

### Install XigmaNAS, if you already haven't

<div class="level3">

See [SUG Section 2.3-Installing XigmaNAS on disk](../installing_xigmanas_on_disk/index.md).

Or you may run it from the CDROM as required for testing.

See [SUG Section 2.2-Using XigmaNAS with the CDROM and a removable disk](../using_xigmanas_with_the_cdrom_and_a_removable_disk_livecd_mode/index.md) (LiveCD mode).

</div>

### Server Configuration

<div class="level3">

For details see [SUG Section 6.4-Service SSH](../services_ssh/index.md)

![documentation setup and user guide ssh](assets/wiki/documentation_setup_and_user_guide_ssh.png)

1 - Enable SSH, then select the Options you will use.

![documentation setup and user guide ssh1](assets/wiki/documentation_setup_and_user_guide_ssh1.png)

2 - Configure the DSA Private Key if you wish to use key based authentication (not necessary if you will use keyboard interactive authentication). For details about configuring Key Authentication please read [SUG Section 2.6.4-Password-less & Key Authentication](../password-less_key_authentication/index.md).

3 - Click the “**SAVE & RESTART**” Button to write your changes to the NAS4Free configuration file. The SSH daemon should now be running.

</div>

### Verify Connection to Server

<div class="level3">

Connect your Client to the Network, and use <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping">PING</a> to verify that you can reach the Server's IP Address. You can also try to open the NAS4Free WebGUI, if you are successful then you have a working connection.

</div>

## Connect To Server

<div class="level2">

Most \*nix distributions come with an SSH client already installed. Windows does not and you will have to find and install a command line SSH client to follow the steps below.

1.  <div class="li">

    Determine the Server's IP Address. My NAS4Free IP Address is 192.168.1.250, the default.

    </div>

2.  <div class="li">

    Open a terminal session in \*nix or a DOS prompt in Windows and enter the following:
    <span class="kw2">ssh</span> <span class="re5">-l</span> <span class="sy0">//</span>login-name<span class="sy0">//</span> 192.168.1.250

    </div>

You will then be prompted for your **password** unless you are using key authentication. If everything goes well you will now be connected to your NAS4Free server.

</div>

### SSH Commands

<div class="level3">

SSH uses the same commands as a \*nix terminal or console. Below are some of the most common ones you might need.

</div>

### Navigating

<div class="level3">

- <div class="li">

  **`/`** - refers to the root directory on the server.

  </div>

<!-- -->

- <div class="li">

  **`./`** - refers to the current directory that you are in.

  </div>

<!-- -->

- <div class="li">

  **`../`** - referes to the parent directory of your current directory.

  </div>

<!-- -->

- <div class="li">

  **`pwd`** - shows what your current directory is - giving the full path.

  </div>

<!-- -->

- <div class="li">

  **`ls`** - lists all the files in your current directory.

  </div>

<!-- -->

- <div class="li">

  **`ls -al`** - lists filenames + information.

  </div>

<!-- -->

- <div class="li">

  **`ls -aR`** - lists filenames + information in all subdirectories.

  </div>

<!-- -->

- <div class="li">

  **`ls -aR | more`** - lists filenames + information in all subdirectories, pausing when the screen becomes full.

  </div>

<!-- -->

- <div class="li">

  **`ls -alR > result.txt`** - lists filenames + information and outputs the results to a file.

  </div>

<!-- -->

- <div class="li">

  **`ls *.html`** - lists all files ending with .html.

  </div>

<!-- -->

- <div class="li">

  **`ls -al/home/usr/sam/`** - lists files + info for /home/usr/sam.

  </div>

<!-- -->

- <div class="li">

  **`cd`** - changes you to a new directory.

  </div>

<!-- -->

- <div class="li">

  **`cd /`** - changes you to the root directory.

  </div>

<!-- -->

- <div class="li">

  **`exit`** - exits ssh.

  </div>

</div>

### Moving, Copying, and Deleting Files

<div class="level3">

- <div class="li">

  **`mv [old name] [new name]`** - move/rename a file.

  </div>

<!-- -->

- <div class="li">

  **`cp [filename] [new filename]`** - copy a file.

  </div>

<!-- -->

- <div class="li">

  **`rm [filename]`** - delete a file.

  </div>

</div>

### Moving, Copying, and Deleting Directories

<div class="level3">

- <div class="li">

  **`mkdir [directoryname]`** - creates a new directory.

  </div>

<!-- -->

- <div class="li">

  **`ls -d */`** - lists all directories within current directory.

  </div>

<!-- -->

- <div class="li">

  **`cp -r [directoryname] [new directoryname]`** - copy a directory and all files/directories in it.

  </div>

<!-- -->

- <div class="li">

  **`rm -r [directoryname]`** - remove a directory. You will be prompted to answer “Yes” or “No” for whether you would like to delete each file in the directory.

  </div>

<!-- -->

- <div class="li">

  **`rm -rf [directoryname]`** - remove a directory and all files and folders in it (no prompting).

  </div>

</div>

### Searching Files and Directories

<div class="level3">

- <div class="li">

  **`find / -name [filename]`** - search the whole server for a file.

  </div>

<!-- -->

- <div class="li">

  **`find ./ -name [filename]`** - search for a file starting with the current directory.

  </div>

<!-- -->

- <div class="li">

  **`grep [text] [filename]`** - search for text within a file.

  </div>

**Example Session:**

larry<span class="sy0">@</span>larry-laptop:\
\$ <span class="kw2">ssh</span> <span class="re5">-l</span> ldkraemer 192.168.1.250\
ldkraemer<span class="sy0">@</span>192.168.1.250<span class="st_h">'s password:\
Last login: Sat Jul 31 11:23:09 2010 from 192.168.1.200\
Copyright (c) 1980, 1983, 1986, 1988, 1990, 1991, 1993, 1994\
The Regents of the University of California. All rights reserved.\
 \
Welcome to NAS4Free!\
 \
\$ ls\
CF_Data_Part2 mysata ramdisk1 ramdisk2\
\$ exit\
Connection to 192.168.1.250 closed.\
larry@larry-laptop:</span>

References:

- <div class="li">

  <a href="http://freeengineer.org/learnUNIXin10minutes.html" class="urlextern" rel="ugc nofollow" title="http://freeengineer.org/learnUNIXin10minutes.html">Learn UNIX in 10 minutes. From freeenginner.org</a>

  </div>

- <div class="li">

  <a href="http://www.webhostgear.com/35.html" class="urlextern" rel="ugc nofollow" title="http://www.webhostgear.com/35.html">Common SSH Commands - Linux Shell Commands</a>

  </div>

</div>

</div>
