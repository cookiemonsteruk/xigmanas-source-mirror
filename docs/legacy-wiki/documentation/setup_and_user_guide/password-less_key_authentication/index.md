<div class="dokuwiki export">

# XigmaNAS - SSH Password-less / Key Authentication

<div class="level1">

**Installed Version - XigmaNAS-x64-LiveCD-12.0.0.4.6625.ISO**

</div>

## Introduction

<div class="level2">

SSH Key Authentication is used so you will not be prompted for a user-name and password when starting a secure, encrypted session. This is especially important if you want to automate your session. It is especially important if you will be transferring data over insecure networks such as the Internet.

This article provides links to information that has been known to help others. There is no best or easiest way to configure Key Authentication, everyone has their own favorite method. Everyone configures their system differently. You should follow the links and read the information, you may have to adapt procedures so they fit with your preferred system configuration. Eventually you will find a process that works great for you.

This article does not cover networking basics you will need to know and configure so you can communicate over the Internet.

</div>

## Prerequisites

<div class="level2">

Before deploying SSH Password-less / Key Authentication you should be familiar with:

- <div class="li">

  Linux file and directory permissions.

  </div>

- <div class="li">

  Mounting and unmounting filesystems.

  </div>

- <div class="li">

  Changing File Permissions and File Ownership.

  </div>

- <div class="li">

  Executing commands in a terminal, CLI or via SSH session.

  </div>

- <div class="li">

  Basic \*nix commands and syntax.

  </div>

- <div class="li">

  What Home directories are and how they are used.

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

You can also look them up on <a href="http://www.freebsd.org/cgi/man.cgi" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi">FreeBSD.org's Man Pages</a>.

</div>

### Install XigmaNAS, if you already haven't

<div class="level3">

See [SUG Section 2.3-Installing XigmaNAS on disk](../installing_xigmanas_on_disk/index.md).

Or you may run it from the CDROM as required for testing.

[SUG Section 2.2-Using XigmaNAS with the CDROM and a removable disk](../using_xigmanas_with_the_cdrom_and_a_removable_disk_livecd_mode/index.md) (LiveCD mode).

</div>

### Configure SSH Server and Client

<div class="level3">

For server details please read [SUG Section 6.4-Service SSH](../services_ssh/index.md). For client configuration and testing please read [SUG Section 2.6.4-SSH Client Basic Configuration](../basic_configuration_connection/index.md).

You should now be capable of communicating via SSH with your server. Use <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping">PING</a> and <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Traceroute" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Traceroute">TRACEROUTE</a> to verify that each Server can reach the other. You can use WebGUI Tab\> **Diagnostics\|Ping** and **Diagnostics\|Traceroute** for this purpose. Finally connect with your client software as explained in [SUG Section 2.6.4-SSH Client Basic Configuration](../basic_configuration_connection/index.md).

</div>

## Configure Password-less / Key Authentication

<div class="level2">

This provides the best level of security while using SSH. The following, high level procedure assumes you have basic knowledge of \*nix and have already configured your SSH client and XigmaNAS SSH server.

We are *starting with a clean XigmaNAS server and clean Linux client that have never connected with each other before and have never been configured for Password-less / Key Authentication*. We will configure Password-less / Key Authentication for the server's root account.

This simple, easy, 7 step procedure will work assuming you faithfully follow the instructions, enter commands exactly as shown in the example session and have not screwed things up already by previously failing with another procedure. Why is this so? Because the folders and files you may already have created will not have proper permissions and the commands must use the existing folders rather than create new, correct ones for you.

1.  <div class="li">

    Open a terminal session.

    </div>

2.  <div class="li">

    Connect to XigmaNAS server via SSH as root using keyboard interactive authentication. This automatically creates \~/.ssh directory and \~/.ssh/known_hosts file on your client with correct permissions ( Windows users may have to create and secure \~/.ssh manually if their SSH client software is not properly configured ).

    </div>

3.  <div class="li">

    Execute ssh-keygen command accepting all defaults. This automatically creates \~/.ssh directory and 2048bit public/private keys.

    </div>

4.  <div class="li">

    Rename your public key to authorized_keys.

    </div>

5.  <div class="li">

    Exit your SSH session.

    </div>

6.  <div class="li">

    Copy your private key from XigmaNAS server root \~/.ssh directory to your client user's \~/.ssh directory. Use whatever secure, encrypted method you like for this, I prefer SCP. If your \*nix distribution does not include SCP by default, then you may have to install it.

    </div>

7.  <div class="li">

    Connect to your XigmaNAS server via SSH, note that this time you are not asked for a password.

    </div>

<div class="plugin_note noteimportant">

This walkthrough needs cleanup/repair because it destroys the client machine's ID (becoming the ID just generated on the NAS), which invalidates all the key authentication already in place from the client to other hosts.

</div>

In the sample session below each step is marked with an echo command.

youruser@ubuntu:\~\$\
youruser@ubuntu:\~# echo STEP#2\
STEP#2\
youruser@ubuntu:\~\$ ssh -l root 192.168.1.233\
The authenticity of host '192.168.1.233 (192.168.1.233)' can't be established.\
DSA key fingerprint is b2:d0:99:cb:6e:b6:53:95:4d:f4:b3:02:1d:bc:32:db.\
Are you sure you want to continue connecting (yes/no)? yes\
Warning: Permanently added '192.168.1.233' (DSA) to the list of known hosts.\
root@192.168.1.233's password: \
Last login: Thu Apr  5 18:20:54 2012 from 192.168.1.233\
Copyright (c) 1980, 1983, 1986, 1988, 1990, 1991, 1993, 1994\
    The Regents of the University of California.  All rights reserved.\
\
Welcome to XigmaNAS!\
\
xigmanas:\~#\
xigmanas:\~# ssh-keygen\
Generating public/private rsa key pair.\
Enter file in which to save the key (/root/.ssh/id_rsa):\
Created directory '/root/.ssh'.\
Enter passphrase (empty for no passphrase):\
Enter same passphrase again:\
Your identification has been saved in /root/.ssh/id_rsa.\
Your public key has been saved in /root/.ssh/id_rsa.pub.\
The key fingerprint is:\
f3:16:93:6a:65:73:b8:38:ab:0a:38:e7:92:8f:07:20 root@xigmanas.local\
The key's randomart image is:\
+--\[ RSA 2048\]----+\
\|                 \|\
\|                 \|\
\|                 \|\
\|E          o     \|\
\|o       S O .    \|\
\|..       B \*     \|\
\|ooo     = +      \|\
\|o=..   . +       \|\
\|.+o .....        \|\
+-----------------+\
\
xigmanas:\~# echo STEP#4\
STEP#4\
xigmanas:\~# mv \~/.ssh/id_rsa.pub \~/.ssh/authorized_keys\
xigmanas:\~# echo STEP#5\
STEP#5\
xigmanas:\~# exit\
logout\
Connection to 192.168.1.233 closed.\
youruser@ubuntu:\~# echo STEP#6\
STEP#6\
youruser@ubuntu:\~\$ scp -p root@192.168.1.233:\~/.ssh/id_rsa \~/.ssh\
root@192.168.1.233's password: \
id_rsa                                        100% 1675     1.6KB/s   00:00 \
youruser@ubuntu:\~# echo STEP#7\
STEP#7\
youruser@ubuntu:\~\$ ssh -l root 192.168.1.233\
Last login: Thu Apr  5 18:22:36 2012 from 192.168.1.233\
Copyright (c) 1980, 1983, 1986, 1988, 1990, 1991, 1993, 1994\
    The Regents of the University of California.  All rights reserved.\
\
Welcome to XigmaNAS!\
\
xigmanas:\~# 

For more details and examples of how to generate keys and use them, please read the following:

- <div class="li">

  <a href="http://www.ibm.com/developerworks/library/l-keyc.html" class="urlextern" rel="ugc nofollow" title="http://www.ibm.com/developerworks/library/l-keyc.html">OpenSSH Key Management by Daniel Robbins</a>. Good, basic explanation.

  </div>

- <div class="li">

  *–dead link **{Setting up SSH with a private key}** –*.

  </div>

- <div class="li">

  *–dead link **{Users passwordless ssh login}** –*.

  </div>

- <div class="li">

  *–dead link **{SSH Security certificate}** –*.

  </div>

- <div class="li">

  *–dead link **{server is refusing key}** –*.

  </div>

- <div class="li">

  *–dead link **{SSH keygen.com does nothing?}** –*

  </div>

- <div class="li">

  <a href="http://www.freebsd.org/cgi/man.cgi?query=ssh&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+7.3-RELEASE&amp;format=html" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=ssh&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+7.3-RELEASE&amp;format=html">OpenSSH Client Documentation</a> - Where you will find information about the SSH client used in XigmaNAS. This is useful for learning how to start a session at the terminal or CLI.

  </div>

- <div class="li">

  <a href="http://www.openssh.org/manual.html" class="urlextern" rel="ugc nofollow" title="http://www.openssh.org/manual.html">OpenSSH Manual pages</a> - Where you will find all the documentation.

  </div>

- <div class="li">

  <a href="http://svnweb.freebsd.org/ports/head/security/ssh-copy-id/files/ssh-copy-id?revision=300897&amp;view=markup" class="urlextern" rel="ugc nofollow" title="http://svnweb.freebsd.org/ports/head/security/ssh-copy-id/files/ssh-copy-id?revision=300897&amp;view=markup">http://svnweb.freebsd.org/ports/head/security/ssh-copy-id/files/ssh-copy-id?revision=300897&amp;view=markup</a>

  </div>

</div>

</div>
