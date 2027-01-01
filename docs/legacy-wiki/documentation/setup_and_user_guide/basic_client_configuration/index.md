<div class="dokuwiki export">

# XigmaNAS - Basic FTP Client Configuration

<div class="level1">

**Installed Version - XigmaNAS-x64-LiveCD-12.3.0.4.8948.ISO**

</div>

## Introduction

<div class="level2">

While CIFS and NFS are file system protocols, which means that whole file systems can be shared on the network, and other computers can use those file systems as if they were attached locally, <span class="abbr" title="File Transfer Protocol">FTP</span> (<a href="http://en.wikipedia.org/wiki/Network_File_System_(protocol)" class="urlextern" rel="ugc nofollow" title="http://en.wikipedia.org/wiki/Network_File_System_(protocol)">File Transfer Protocol</a>) is a TCP protocol for uploading and downloading files between computers. <span class="abbr" title="File Transfer Protocol">FTP</span> works on a client/server model. The server component is called an <span class="abbr" title="File Transfer Protocol">FTP</span> daemon. It continuously listens for <span class="abbr" title="File Transfer Protocol">FTP</span> requests from remote clients. When a request is received, it manages the login and sets up the connection. For the duration of the session it executes any of commands sent by the <span class="abbr" title="File Transfer Protocol">FTP</span> client.

Access to an <span class="abbr" title="File Transfer Protocol">FTP</span> server can be managed in one of two ways:

1.  <div class="li">

    Anonymous.

    </div>

2.  <div class="li">

    Authenticated.

    </div>

In the Anonymous mode, remote clients can access the <span class="abbr" title="File Transfer Protocol">FTP</span> server by using the default user account called “anonymous” or “ftp” and sending an email address as the password.

In the Authenticated mode a user must have an account and a password. User access to the <span class="abbr" title="File Transfer Protocol">FTP</span> server directories and files is dependent on the permissions defined for the account used at login. As a general rule, the <span class="abbr" title="File Transfer Protocol">FTP</span> daemon will hide the root directory of the <span class="abbr" title="File Transfer Protocol">FTP</span> server, and provide access only to the <span class="abbr" title="File Transfer Protocol">FTP</span> Home directory. This hides the rest of the file system from remote sessions.

<div class="plugin_note notewarning">

Warning - Enabling anonymous <span class="abbr" title="File Transfer Protocol">FTP</span> upload can be an extreme security risk. It is best to not enable anonymous upload on servers accessed directly from the Internet.

</div>

Traditional <span class="abbr" title="File Transfer Protocol">FTP</span> is rather insecure. When you login, your *username* and *password* are transmitted in clear text, raising the possibility of your credentials being 'sniffed' by a malicious person. Fortunately there's an easy answer to this. You can quite easily configure your <span class="abbr" title="File Transfer Protocol">FTP</span> server to use OpenSSL encryption, so that username & password, and even data files, are encrypted during transfer. For details see:

- <div class="li">

  [SUG Section 2.6.2-Secure SFTP Configuration](../secure_sftp_configuration/index.md)

  </div>

- <div class="li">

  [SUG Section 2.6.2-Secure FTPES Configuration](../secure_ftpes_configuration/index.md)

  </div>

</div>

## Prerequisites

<div class="level2">

Before deploying <span class="abbr" title="File Transfer Protocol">FTP</span> on XigmaNAS you should be familiar with:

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

  man ftp

  </div>

You can also look them up on <a href="http://www.freebsd.org/cgi/man.cgi" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi">FreeBSD.org's Man Pages</a>.

</div>

### Install XigmaNAS, if you already haven't.

<div class="level3">

See [SUG Section 2.3-Installing XigmaNAS on disk](../installing_xigmanas_on_disk/index.md).

Or you may run it from the CDROM as required for testing.

See [SUG Section 2.2-Using XigmaNAS with the CDROM and a removable disk](../using_xigmanas_with_the_cdrom_and_a_removable_disk_livecd_mode/index.md) (LiveCD mode).

</div>

### Basic FTP COMMANDS

<div class="level3">

The following are basic commands you can use with a CLI to manage your <span class="abbr" title="File Transfer Protocol">FTP</span> session. These commands should work on Windows and Linux clients.

- <div class="li">

  delete – Deletes the file in the remote directory.

  </div>

- <div class="li">

  lcd – Changes directory on your local machine.

  </div>

- <div class="li">

  mkdir – Makes a new directory within the current remote directory.

  </div>

- <div class="li">

  mget – Copies multiple files from the remote machine to the local machine. You will be prompted for a Y/N answer before transferring each file, unless you use the “Prompt Off” command before hand.

  </div>

- <div class="li">

  mput – Copies multiple files from the local machineto the remote machine. You will be prompted for a Y/N answer before transferring each file, unless you use the “Prompt Off” command before hand.

  </div>

- <div class="li">

  put – Copies a file from the local machine to the remote machine.

  </div>

- <div class="li">

  pwd – Displays the current working directory on the remote machine.

  </div>

- <div class="li">

  rmdir – Deletes a directory in the current remote machine.

  </div>

- <div class="li">

  quit – Exits ftp.

  </div>

</div>

### Server Configuration

<div class="level3">

For details about the <span class="abbr" title="File Transfer Protocol">FTP</span> service please see [SUG Section 6.2-FTP-File Transfer Protocol](../ftp-file_transfer_protocol/index.md).

![documentation setup and user guide ftp client1](assets/wiki/documentation_setup_and_user_guide_ftp_client1.png)\
1 - Enable <span class="abbr" title="File Transfer Protocol">FTP</span>, and select the parameters/options you want to use for access.

![documentation setup and user guide ftp client2](assets/wiki/documentation_setup_and_user_guide_ftp_client2.png)\
2 - Then click the “**Save and Restart**” Button.

</div>

### Verify Connection to Server

<div class="level3">

Connect your Client to the Network, and use <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ping">PING</a> to verify that you can reach the Server's IP Address. You can also try to open the XigmaNAS WebGUI, if you are successful then you have a working connection.

</div>

### Client Software

<div class="level3">

Linux and Windows both have built-in, CLI based, <span class="abbr" title="File Transfer Protocol">FTP</span> clients. Most people will probably prefer a <span class="abbr" title="Graphical User Interface">GUI</span> based client. A popular client is <a href="http://filezilla-project.org/" class="urlextern" rel="ugc nofollow" title="http://filezilla-project.org/">Filezilla</a>, and Filezilla supports a version for most Operating Systems. There are many others and you can use Google to find one that's right for you.

</div>

# Testing your FTP service and connection.

<div class="level1">

The <span class="abbr" title="File Transfer Protocol">FTP</span> service should now be running, so let's test the <span class="abbr" title="File Transfer Protocol">FTP</span> Connection manually, with the CLI, before trying to use Filezilla. If you can't login, it's likely that there is no account created for you.

1 - Open a Terminal Window (Console, CLI).

2 - Type the following:

<span class="kw2">ftp</span> 192.168.1.250

3 - Logon to <span class="abbr" title="File Transfer Protocol">FTP</span>: If Anonymous Users was selected, your username will be *anonymous,* otherwise for local users, enter your *username* and press the “**ENTER**” key. Enter your Password and press the “**ENTER**” key. You should see something like this:

Connected to 192.168.1.250\
220 ProFTPD 1.3.2e Server (ldkxigmanas FTP Server) \[::ffff:192.168.1.250\]\
Name (192.168.1.250:larry): ldk\
331 Password required for ldk\
Password:\
230-Welcome to XigmaNAS FTP Server\
230 User ldk logged in\
Remote system type is UNIX.\
Using binary mode to transfer files.\
ftp\>

4 - Type the following:

<span class="kw2">ls</span>

5 - You should see the following:

ftp\> ls200 PORT command successful\
150 Opening ASCII mode data connection for file list\
drwxrwxrwx 3 root wheel 512 Jul 18 12:24 CF_Data_Part2\
drwxrwxrwx 8 root wheel 7680 Jul 25 12:51 mysata\
drwxr-xr-x 4 root wheel 512 Jul 21 13:45 ramdisk1\
drwxr-xr-x 3 root wheel 512 Jul 21 13:45 ramdisk2\
226 Transfer complete\
ftp\>

6 - Exit <span class="abbr" title="File Transfer Protocol">FTP</span>:

<span class="kw2">ftp</span><span class="sy0">\></span>quit

This procedure just verified that you can connect manually using ftp. You will use the Menu's from Filezilla to transfer files.

REF: <a href="#basic_ftp_commands" class="wikilink1" title="documentation:setup_and_user_guide:basic_client_configuration ↵">Basic FTP Commands</a>

</div>

# Configuring FTP Access Behind a Firewall

<div class="level1">

If you want to use XigmaNAS behind a NAT box (router or firewall) that does not support <span class="abbr" title="File Transfer Protocol">FTP</span> you should:

1.  <div class="li">

    Configure your NAT box (router or firewall) to forward port (TCP 21 and a RANGE of TCP ports) to your XigmaNAS

    </div>

2.  <div class="li">

    Add your public IP address on the ‘Passive IP address’ field

    </div>

3.  <div class="li">

    Add your lower TCP port of your configured range on the ‘pasv_min_port’ field

    </div>

4.  <div class="li">

    Add your high TCP port of your configured range on the ‘pasv_max_port’ field

    </div>

5.  <div class="li">

    Enable ‘NAT Mode’

    </div>

You will be opening several ports, *these are generic instructions and it may be wise for you to consult the manufacturers' manual for information specific to your equipment and application*. Port 21 may be blocked by some ISP's and therefore you may need to use another unassigned port, which probably would be a wise decision. For best results don't use known port numbers at all, use unassigned, private ports per <a href="http://www.iana.org/assignments/port-numbers" class="urlextern" rel="ugc nofollow" title="http://www.iana.org/assignments/port-numbers">IANA</a> recommendations. If you have trouble configuring your router or getting it to work, look for help on the manufacturers' website or Google.

![documentation setup and user guide ftp client3](assets/wiki/documentation_setup_and_user_guide_ftp_client3.png)

</div>

</div>
