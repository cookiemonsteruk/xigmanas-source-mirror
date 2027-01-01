<div class="dokuwiki export">

# 6.2-Services FTP – File Transfer Protocol

<div class="level1">

![documentation setup and user guide services.ftp.menu](assets/wiki/documentation_setup_and_user_guide_services.ftp.menu.png)

Using the Drop Down Navigation Menu on the top of the page, below the XigmaNAS logo, click “**SERVICES**” then select “**<span class="abbr" title="File Transfer Protocol">FTP</span>**”. On this page you can enable or disable the <span class="abbr" title="File Transfer Protocol">FTP</span> service, configure <span class="abbr" title="File Transfer Protocol">FTP</span>, and manage <span class="abbr" title="File Transfer Protocol">FTP</span> modules. XigmaNAS uses <a href="http://www.proftpd.org/" class="urlextern" rel="ugc nofollow" title="http://www.proftpd.org/">ProFTPD</a>, a highly configurable <span class="abbr" title="GNU General Public License">GPL</span>-licensed <span class="abbr" title="File Transfer Protocol">FTP</span> server.

While CIFS and NFS are file system protocols, which means that whole file systems can be shared on the network and other computers can use those file systems as if they were attached locally, <span class="abbr" title="File Transfer Protocol">FTP</span> (<a href="https://en.wikipedia.org/wiki/Network_File_System_(protocol)" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/Network_File_System_(protocol)">File Transfer Protocol</a>) is more limited in that it is designed just for the transfer of files from one computer or server to another computer.

If you have a Linux machine that needs access to XigmaNAS, it’s another protocol that can be used. If you wish to permit <span class="abbr" title="File Transfer Protocol">FTP</span> access to the XigmaNAS Storage Drive/s you can Enable the <span class="abbr" title="File Transfer Protocol">FTP</span> Service.

<div class="plugin_note notewarning">

Warming - Traditional <span class="abbr" title="File Transfer Protocol">FTP</span> is rather insecure. When you login, your *username* and *password* are transmitted in clear text, raising the possibility of your credentials being 'sniffed' by a malicious person. Fortunately there's an easy answer to this. You can quite easily configure your <span class="abbr" title="File Transfer Protocol">FTP</span> server to use OpenSSL encryption, so that username & password, and even data files, are encrypted during transfer. It takes just a few simple steps:

- <div class="li">

  Configure <span class="abbr" title="File Transfer Protocol">FTP</span> in XigmaNAS for SFTP, and use Filezilla or similar for Secure Transfers. Read [Secure SFTP Configuration](../secure_sftp_configuration/index.md) for details

  </div>

- <div class="li">

  Configure <span class="abbr" title="File Transfer Protocol">FTP</span> in XigmaNAS for FTPES, and use Filezilla or similar software for Secure Transfers. Read [Secure FTPES Configuration](../secure_ftpes_configuration/index.md) for details

  </div>

</div>

</div>

## File Transfer Protocol

<div class="level2">

![documentation setup and user guide ftp client1](assets/wiki/documentation_setup_and_user_guide_ftp_client1.png)

Click the “**ENABLE**” box in the upper right corner to disable or enable the service as desired.

**TCP Port:** The default port for normal transfers is 21. If you will use secure transfers you will be changing to port 22.

<div class="plugin_note noteimportant">

Do not forget to setup proper port forwarding in your network/wifi router!

</div>

\

**Number of Clients:** The Maximum number of simultaneous clients that can connect.

**Maximum Connections per IP:** The Maximum number of connections per IP address. (0=unlimited)

**Maximum Login Attempts:** The Maximum number of allowed password attempts before being disconnected.

**Timeout:** The Maximum idle time (in seconds) before disconnection.

**Permit Root Login:** Specifies whether connecting user is allowed to login as Superuser (root) directly.

<div class="plugin_note noteimportant">

Important - Use this option with care, as it can be a security risk.

</div>

\

**Anonymous Users Only:** Enables users to login anonymously.

**Local Users Only:** Enables local users ( those you create on the server ) to login and disables anonymous logins.

**Banner:** Greeting banner displayed by <span class="abbr" title="File Transfer Protocol">FTP</span> when a connection is first made.

</div>

## Advanced Settings

<div class="level2">

![documentation setup and user guide ftp client2](assets/wiki/documentation_setup_and_user_guide_ftp_client2.png)

**Create Mask:** Use this option to set a new default file creation mask (077 is the initial default)

**Directory Mask:** Use this option to set a new default directory creation mask (022 is the initial default)

**FXP:** Enables <a href="https://en.wikipedia.org/wiki/http://www.proftpd.org/docs/howto/FXP.html" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://www.proftpd.org/docs/howto/FXP.html">FXP Protocol</a>. FXP allows transfers between two remote servers without any file data going to the clients asking for the transfer.

<div class="plugin_note noteimportant">

Important - Use this option with care, as it can be a security risk.

</div>

\

**Resume:** Allows clients to resume interrupted uploads and downloads.

**Default Root:** If enabled, a <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Chroot" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Chroot">chroot operation</a> is performed immediately after client authentication. This can be used to isolate the client from a portion of the host system filespace.

**Ident Protocol:** When a client initially connects to a server the <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ident" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Ident">ident protocol</a> is used to attempt to identify the remote username.

**Reverse <span class="abbr" title="Domain Name System">DNS</span> Lookup:** Enables <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Reverse_DNS_lookup" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Reverse_DNS_lookup">reverse DNS lookup</a> on the remote host's IP address for incoming active mode data connections and outgoing passive mode data connections.

**Masquerade Address:** Causes the server to display the network information for the specified IP address or <span class="abbr" title="Domain Name System">DNS</span> hostname to the client, on the assumption that the IP address or <span class="abbr" title="Domain Name System">DNS</span> host is acting as a NAT gateway or port forwarder for the server.

![documentation setup and user guide services.ftp.passive](assets/wiki/documentation_setup_and_user_guide_services.ftp.passive.png)

**Passive Ports:**

- <div class="li">

  **Minimum:** The minimum port to allocate for PASV data connection. (0 = use any)

  </div>

- <div class="li">

  **Maximum:** The maximum port to allocate for PASV data connection. (0 = use any)

  </div>

**Local User Bandwidth:**

- <div class="li">

  **Upload:** Local user upload bandwidth in K/B/s. (Empty = infinity)

  </div>

- <div class="li">

  **Download:** Local user download bandwidth in K/B/s. (Empty = infinity)

  </div>

![documentation setup and user guide services.ftp.ssl](assets/wiki/documentation_setup_and_user_guide_services.ftp.ssl.png)

**SSL/TLS:** Enables or disables <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Transport_Layer_Security" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Transport_Layer_Security">TLS/SSL</a> Connections. From 10.1.0.2 series SSL has been removed and TLS is the only option.

**Certificate:** <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/X.509" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/X.509">X.509 Certificate</a> will be inserted here in .PEM format.

**Private Key:** <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/RSA" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/RSA">RSA Private Key</a> will be inserted here in .PEM format.

**TLS Only:** ONLY allow TLS connections, nothing else.

**Auxiliary Parameters:** See the <a href="http://www.proftpd.org/" class="urlextern" rel="ugc nofollow" title="http://www.proftpd.org/">ProFTPD</a> documentation for these Parameters.

</div>

## Save the Configuration settings:

<div class="level2">

1.  <div class="li">

    Make sure there is a check mark in the “**ENABLE**” box at the top right of the page.

    </div>

2.  <div class="li">

    Click the “**SAVE & RESTART**” Button.

    </div>

The <span class="abbr" title="File Transfer Protocol">FTP</span> service should now be running, you should test to make sure that everything is working properly. Brief test procedures are in **SUG Section 2.6.2 (NEED TO BE ADDED)**

</div>

</div>
