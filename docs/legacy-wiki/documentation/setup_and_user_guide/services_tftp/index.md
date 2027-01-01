<div class="dokuwiki export">

# 6.3-Services TFTP

<div class="level1">

![documentation setup and user guide tftp menu](assets/wiki/documentation_setup_and_user_guide_tftp_menu.png)

Using the Drop Down Navigation Menu on the top of the page, below the NAS4Free logo, click on “**SERVICES**”, then select “**TFTP**”. On this page you can enable or disable the TFTP service and create, delete and manage the TFTP server.

</div>

## Trivial File Transfer Protocol

<div class="level2">

<a href="https://en.wikipedia.org/wiki/%20http://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/ http://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol">Trivial File Transfer Protocol</a> (TFTP) is a simple protocol to transfer files. It has been implemented on top of the <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/User_Datagram_Protocol" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/User_Datagram_Protocol">User Datagram Protocol</a> (UDP) using port number 69. TFTP is designed to be small and easy to implement, therefore, lacks most of the features of a regular <span class="abbr" title="File Transfer Protocol">FTP</span>. TFTP only reads and writes files (or mail) from/to a remote server. It cannot list directories, and currently has no provisions for user authentication.

In TFTP, any transfer begins with a request to read or write a file, which also serves to request a connection. If the server grants the request, the connection is opened and the file is sent in fixed length blocks of 512 bytes. Each data packet contains one block of data, and must be acknowledged by an acknowledgment packet before the next packet can be sent.

A data packet of less than 512 bytes signals termination of a transfer. If a packet gets lost in the network, the intended recipient will timeout and may retransmit his last packet (which may be data or an acknowledgment), thus causing the sender of the lost packet to retransmit that lost packet.

The sender has to keep just one packet on hand for retransmission, since the lock step acknowledgment guarantees that all older packets have been received. Notice that both machines involved in a transfer are considered senders and receivers. One sends data and receives acknowledgments, the other sends acknowledgments and receives data. Three modes of transfer are currently supported by TFTP: netascii, that it is 8 bit ascii; octet (This replaces the “binary” mode of previous versions of this document.) raw 8 bit bytes; mail, netascii characters sent to a user rather than a file. Additional modes can be defined by pairs of cooperating hosts.

</div>

### Uses

<div class="level3">

- <div class="li">

  TFTP is used by technicians to read files from, or write files to, a remote server, it is not used for file sharing or multi-user access to large libraries.

  </div>

- <div class="li">

  Due to the lack of security, it is dangerous over the open Internet. Thus, TFTP is generally only used on private, local networks, usually for maintenance purposes such as backing up configuration files, storing & distributing patches and updates, etc..

  </div>

</div>

### Additional Details

<div class="level3">

- <div class="li">

  The original versions of TFTP, prior to <a href="https://tools.ietf.org/html/rfc1350" class="urlextern" rel="ugc nofollow" title="https://tools.ietf.org/html/rfc1350">RFC 1350</a>, displayed a particularly bad protocol flaw, which was named <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Sorcerer%2527s_Apprentice_Syndrome" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Sorcerer%2527s_Apprentice_Syndrome">Sorcerer's Apprentice Syndrome</a> (after the “<a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Sorcerer%2527s_Apprentice" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Sorcerer%2527s_Apprentice">Sorcerer's Apprentice</a>” segment of <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Fantasia_%2528film%2529" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Fantasia_%2528film%2529">Fantasia</a>) when it was discovered.

  </div>

- <div class="li">

  In the early days of work on the <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/TCP/IP" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/TCP/IP">TCP/IP</a> protocol suite, TFTP was often the first protocol implemented on a new host type, because it was so simple.

  </div>

- <div class="li">

  TFTP support appeared first as part of 4.3 BSD.

  </div>

</div>

### Disadvantages of TFTP

<div class="level3">

- <div class="li">

  TFTP cannot list directory contents.

  </div>

- <div class="li">

  TFTP has no authentication or encryption mechanisms.

  </div>

- <div class="li">

  TFTP allows big data packets which may burst and cause delay in transmission.

  </div>

- <div class="li">

  TFTP cannot download files larger than 1 Terabyte.

  </div>

Ref: <a href="https://en.wikipedia.org/wiki/%20http://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/ http://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol">Trivial File Transfer Protocol</a>

</div>

## Services\|TFTP

<div class="level2">

![documentation setup and user guide tftp service](assets/wiki/documentation_setup_and_user_guide_tftp_service.png)

**Directory:** This is the path to the directory ( folder ) that is to be shared using TFTP. The format of this is /mnt/storagename/folder where *storagename* is the mount point name. Click on ![documentation setup and user guide basic.picker](assets/wiki/documentation_setup_and_user_guide_basic.picker.png) to the right of the text box. This will bring up a simple file system browser. Click the desired mount point and click “OK”. The mount point will be added to the Path.

**Allow New Files:** If enabled, New files are allowed to be created. (Default is only already existing files can be uploaded.)

**Advanced settings**

**Port:** The port to listen to. Default port is defined in /etc/services (Usually 69).

**Username:** From the pulldown menu you can specify the *user* or *username* which the service will run as.

**Umask:** Sets the umask for newly created files to the specified value. (Default = Zero)

**Timeout:** Default timeout setting. (Default is 1000000)

**Max Block Size:** Specifies the maximum block size. (From 512 to 65464)

**Extra Options:** Please consult the <a href="https://www.freebsd.org/cgi/man.cgi?query=tftpd&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE&amp;format=html" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=tftpd&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE&amp;format=html">TFTPD Man page</a> for switches that can optionally be used here.

</div>

## Save the Configuration Settings

<div class="level2">

1.  <div class="li">

    Make sure there is a check mark in the “**ENABLE**” box at the top right of the page.

    </div>

2.  <div class="li">

    Click the “**SAVE & RESTART**” Button.

    </div>

The TFTP service should now be running, you should test to make sure that everything is working properly. Brief test procedures are in [SUG Section 2.6.3-Testing & Connecting](../testing_connecting/index.md).

</div>

</div>
