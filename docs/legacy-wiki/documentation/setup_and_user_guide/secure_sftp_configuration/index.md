<div class="dokuwiki export">

# Secure SFTP Configuration

<div class="level1">

</div>

## Introduction

<div class="level2">

The “SFTP” abbreviation is often mistakenly used to specify some kind of Secure <span class="abbr" title="File Transfer Protocol">FTP</span>, by which people most often mean FTPS. Another (similar) mistake is that SFTP is thought to be some kind of <span class="abbr" title="File Transfer Protocol">FTP</span> over SSL. In fact, SFTP is an abbreviation of “SSH File Transfer Protocol.” This is not <span class="abbr" title="File Transfer Protocol">FTP</span> over SSL and not <span class="abbr" title="File Transfer Protocol">FTP</span> over SSH (which is also technically possible, but very rare).

SFTP is a binary protocol, the latest version of which is standardized in <span class="abbr" title="Request for Comments">RFC</span> 4253. All commands (requests) are packed to binary messages and sent to the server, which replies with binary reply packets. In later versions, SFTP has been extended to provide not just file upload/download operations, but also some file-system operations, such as file lock, symbolic link creation, and so forth.

Both FTPS and SFTP use a combination of an asymmetric algorithm (RSA, DSA), a symmetric algorithm (DES/3DES, AES, Twhofish and so on), and a key-exchange algorithm. For authentication, FTPS (or, to be more precise, SSL/TLS protocol under <span class="abbr" title="File Transfer Protocol">FTP</span>) uses X.509 certificates, whereas SFTP (SSH protocol) uses SSH keys.

X.509 certificates include the public key and certain information about the certificate owner. This information lets the other side verify the integrity of the certificate itself and authenticity of the certificate owner. Verification can be done both by computer and to some extent by the human. An X.509 certificate has an associated private key that is usually stored separately from the certificate for security reasons.

A SSH key contains only a public key (the associated private key is stored separately). It doesn't contain any information about the owner of the key. Neither does it contain information that lets one reliably validate the integrity and authenticity. Some SSH software implementations use X.509 certificates for authentication, but in fact they don't validate the whole certificate chain—only the public key is used (which makes such authentication incomplete and similar to SSH key authentication).

</div>

### SFTP Pros:

<div class="level3">

- <div class="li">

  Has good standards background that strictly defines most (if not all) aspects of operations

  </div>

- <div class="li">

  Has only one connection (no need for DATA connection)

  </div>

- <div class="li">

  The connection is always secured

  </div>

- <div class="li">

  The directory listing is uniform and machine-readable

  </div>

- <div class="li">

  The protocol includes operations for permission and attribute manipulation, file locking, and more functionality

  </div>

</div>

### SFTP Cons:

<div class="level3">

- <div class="li">

  The communication is binary and can't be logged “as is” for human reading

  </div>

- <div class="li">

  SSH keys are harder to manage and validate

  </div>

- <div class="li">

  The standards define certain things as optional or recommended, which leads to certain compatibility problems between different software titles from different vendors

  </div>

- <div class="li">

  No server-to-server copy and recursive directory removal operations

  </div>

- <div class="li">

  No built-in SSH/SFTP support in VCL and .NET frameworks

  </div>

</div>

## Basic Configuration Steps

<div class="level2">

1.  <div class="li">

    Generate Self-Signed Certificate & Private Key.

    </div>

2.  <div class="li">

    Copy & Paste Certificate into XigmaNAS WebGUI Tab\> **System\|General Setup**.

    </div>

3.  <div class="li">

    Copy & Paste Private Key into XigmaNAS WebGUI Tab\> **System\|General Setup**.

    </div>

4.  <div class="li">

    Configure XigmaNAS User Account for SFTP, see [SUG Section 7.1-User Management](../user_management/index.md)

    </div>

5.  <div class="li">

    Connect with a Secure Client - eg. <a href="http://filezilla-project.org/" class="urlextern" rel="ugc nofollow" title="http://filezilla-project.org/">Filezilla</a>.

    </div>

</div>

## 1. Self-signed SSL certificate and private key

<div class="level2">

In cryptography and computer security, a **self-signed certificate** is an identity certificate that is signed by its own creator. That is, the person that created the certificate also signed off on its legitimacy. By using X.509 PKI schemes, one believes/trusts the certificate by definition.

</div>

### Generate Certificate in Windows.

<div class="level3">

Windows solution via abylon SELFCERT.

<div class="table sectionedit8">

<table class="inline">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="row0">
<td class="col0 leftalign">![documentation setup and user guide sftp selfcert](assets/wiki/documentation_setup_and_user_guide_sftp_selfcert.png)</td>
<td class="col1 leftalign">Download abylon SELFCERT from <a href="http://www.abylonsoft.com/selfcert/" class="urlextern" rel="ugc nofollow" title="http://www.abylonsoft.com/selfcert/">Abylonsoft</a><br />
Install and run the program.<br />
Create a certificate, and open the *.pem file.</td>
</tr>
</tbody>
</table>

</div>

Other ways to create your Certificate and Private Key in Windows are available:

- <div class="li">

  Install <a href="http://wiki.filezilla-project.org/FTPS_using_Explicit_SSL/TLS_howto_%28Server%29" class="urlextern" rel="ugc nofollow" title="http://wiki.filezilla-project.org/FTPS_using_Explicit_SSL/TLS_howto_%28Server%29">Filezilla Server</a> and follow their instructions.

  </div>

- <div class="li">

  Install <a href="http://www.cygwin.com/" class="urlextern" rel="ugc nofollow" title="http://www.cygwin.com/">CYGWIN</a> and follow their instructions.

  </div>

- <div class="li">

  Install OpenSSL for Windows, executables for various versions can be downloaded from <a href="http://www.shininglightpro.com/products/Win32OpenSSL.html" class="urlextern" rel="ugc nofollow" title="http://www.shininglightpro.com/products/Win32OpenSSL.html">Shining Light Productions</a>.

  </div>

</div>

### Generate Certificate in Linux.

<div class="level3">

Linux solution via OpenSSL.

Generate a Self-signed HTTPS certificate and private key in terminal ( CLI ).

openssl req <span class="re5">-new</span> <span class="re5">-x509</span> <span class="re5">-nodes</span> <span class="re5">-sha1</span> <span class="re5">-days</span> <span class="nu0">365</span> <span class="re5">-newkey</span> rsa:<span class="nu0">1024</span> <span class="sy0">\></span> nas4freekb.cert

![documentation setup and user guide sftp selfcert linux](assets/wiki/documentation_setup_and_user_guide_sftp_selfcert_linux.png)\
Sample session using openssl to create certificate shown above.

</div>

## 2. Copy & Paste Certificate

<div class="level2">

</div>

### Windows

<div class="level3">

![documentation setup and user guide sftp wordpad](assets/wiki/documentation_setup_and_user_guide_sftp_wordpad.png)

Open the certificate using Notepad or Wordpad and copy (Ctrl+C) the Certificate section.\

<div class="plugin_note notewarning">

Warning - Make no changes and do not save the file in Windows, doing so will change \*nix type line ends (LF) to Windows (CRLF) and possibly damage the data.

</div>

</div>

### Linux

<div class="level3">

![documentation setup and user guide sftp cli](assets/wiki/documentation_setup_and_user_guide_sftp_cli.png)

cat the certificate file, select the contents and copy (Ctrl+C) or (Shift+Ctrl+C) depending on your terminal.

![documentation setup and user guide sftp pastecert](assets/wiki/documentation_setup_and_user_guide_sftp_pastecert.png)

Paste the certificate (Ctrl+V) to WebGUI Tab\> **System\|General Setup** \> **WebGUI** section \> **Certificate**.

<div class="plugin_note noteimportant">

Important - **Certificate** and **Private Key** text boxes are only available if you are using HTTPS as the WebGUI **Protocol**.

</div>

</div>

## 3. Copy & Paste Private Key

<div class="level2">

</div>

### Windows

<div class="level3">

![documentation setup and user guide sftp key](assets/wiki/documentation_setup_and_user_guide_sftp_key.png)

Open the certificate using Notepad or Wordpad and copy (Ctrl+C) the Private Key section.\

<div class="plugin_note notewarning">

Warning - Make no changes and do not save the file in Windows, doing so will change \*nix type line ends (LF) to Windows (CRLF) and possibly damage the data.

</div>

</div>

### Linux

<div class="level3">

![documentation setup and user guide sftp cli2](assets/wiki/documentation_setup_and_user_guide_sftp_cli2.png)

cat the private key file, select the contents and copy (Ctrl+C) or (Shift+Ctrl+C) depending on your terminal.

![documentation setup and user guide sftp keypaste](assets/wiki/documentation_setup_and_user_guide_sftp_keypaste.png)

Paste the private key (Ctrl+V) to WebGUI Tab\> **System\|General Setup** \> **WebGUI** section \> **Private Key**.

<div class="plugin_note noteimportant">

Important - **Certificate** and **Private Key** text boxes are only available if you are using HTTPS as the WebGUI **Protocol**.

</div>

</div>

#### Save the Configuration settings

<div class="level4">

Click the “SAVE” Button. You should re-boot your server to ensure activation of these new settings.

</div>

## 4. Configure XigmaNAS User Account - Enable a Shell

<div class="level2">

![documentation setup and user guide sftp conf1](assets/wiki/documentation_setup_and_user_guide_sftp_conf1.png)

To connect using SFTP you must have a properly configured user account. You could just use root, but this is not recommended for security reasons. You should create an account on XigmaNAS so that SFTP can login, see [SUG Section 7.1-User Management](../user_management/index.md). Make sure you select a proper **SHELL** instead of **NOLOGIN** for your new user. I used sh in my configuration. Additional **GROUPS** that I selected are <span class="abbr" title="File Transfer Protocol">FTP</span> (Primary), SSHD, WHEEL, and ADMIN.

</div>

#### Save the Configuration settings

<div class="level4">

Click the “SAVE” Button.

</div>

## 5. Connect to XigmaNAS with a Secure Client.

<div class="level2">

There are several free programs available that can provide secure connections supporting AUTH TLS / SSL / SFTP.

<div class="table sectionedit18">

| Client Software | Windows | Linux |
|----|----|----|
| <a href="http://www.filezilla-project.org/" class="urlextern" rel="ugc nofollow" title="http://www.filezilla-project.org/">FileZilla</a> | ![documentation setup and user guide basic check](assets/wiki/documentation_setup_and_user_guide_basic_check.png) | ![documentation setup and user guide basic check](assets/wiki/documentation_setup_and_user_guide_basic_check.png) |
| <a href="http://winscp.net/" class="urlextern" rel="ugc nofollow" title="http://winscp.net/">WinSCP</a> | ![documentation setup and user guide basic check](assets/wiki/documentation_setup_and_user_guide_basic_check.png) |  |
| <a href="http://www.fireftp.mozdev.org/" class="urlextern" rel="ugc nofollow" title="http://www.fireftp.mozdev.org/">FireFTP</a> |  | ![documentation setup and user guide basic check](assets/wiki/documentation_setup_and_user_guide_basic_check.png) |
| <a href="http://www.coreftp.com/" class="urlextern" rel="ugc nofollow" title="http://www.coreftp.com/">CoreFTP</a> | ![documentation setup and user guide basic check](assets/wiki/documentation_setup_and_user_guide_basic_check.png) |  |
| <a href="http://www.CuteFTP.com/" class="urlextern" rel="ugc nofollow" title="http://www.CuteFTP.com/">CuteFTP</a> | ![documentation setup and user guide basic check](assets/wiki/documentation_setup_and_user_guide_basic_check.png) |  |

</div>

REF: <a href="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Comparison_of_FTP_client_software%255B/url" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/http://en.wikipedia.org/wiki/Comparison_of_FTP_client_software%255B/url">http://en.wikipedia.org/wiki/Comparison_of_FTP_client_software</a>

\
![documentation setup and user guide sftp fz1](assets/wiki/documentation_setup_and_user_guide_sftp_fz1.png)

![documentation setup and user guide sftp fz2](assets/wiki/documentation_setup_and_user_guide_sftp_fz2.png)

In the illustrations above FileZilla was used as client.

------------------------------------------------------------------------

**Thanks to danmero for original <a href="http://www.freenaskb.info/kb/?View=entry&amp;EntryID=284" class="urlextern" rel="ugc nofollow" title="http://www.freenaskb.info/kb/?View=entry&amp;EntryID=284">KnowledgeBase article</a>.**

**Thanks to ldkraemer for original contribution of this section.**

</div>

</div>
