<div class="dokuwiki export">

# Secure FTPES Configuration

<div class="level1">

</div>

## Introduction

<div class="level2">

Two separate methods were developed to invoke client security for use with <span class="abbr" title="File Transfer Protocol">FTP</span> clients: ***Explicit*** or ***Implicit***. The *explicit* method is a legacy compatible implementation where FTPS aware clients can invoke security with an FTPS aware server without breaking overall <span class="abbr" title="File Transfer Protocol">FTP</span> functionality with non-FTPS aware clients. The *implicit* method requires that all clients of the FTPS server be aware that SSL is to be used on the session, and thus is incompatible with non-FTPS-aware clients.

In explicit mode (also known as **FTPES**), an FTPS client must “explicitly request” security from an FTPS server, and then step-up to a mutually agreed encryption method. If a client does not request security, the FTPS server can either allow the client to continue insecure or refuse/limit the connection.

The mechanism for negotiating authentication and security with <span class="abbr" title="File Transfer Protocol">FTP</span> was added under <a href="http://tools.ietf.org/html/rfc2228" class="urlextern" rel="ugc nofollow" title="http://tools.ietf.org/html/rfc2228">RFC 2228</a>, which included the new <span class="abbr" title="File Transfer Protocol">FTP</span> command **AUTH**. While this <span class="abbr" title="Request for Comments">RFC</span> does not explicitly define any required security mechanisms (ie. SSL or TLS), it does require that the FTPS client will challenge the FTPS server with a mutually known mechanism. If the FTPS client challenges the FTPS server with an unknown security mechanism, the FTPS server will respond to the **AUTH** command with error code *504 (not supported)*. Clients could determine which mechanisms were supported by querying the FTPS server with the **FEAT** command, although it should be noted that servers are not necessarily required to be honest in disclosing what levels of security they support. Common methods of invoking FTPS security include **AUTH TLS** and **AUTH SSL**.

Traditional <span class="abbr" title="File Transfer Protocol">FTP</span> is rather insecure. When you login, your username and password are transmitted in clear text, raising the possibility of your credentials being 'sniffed' by a malicious person. Fortunately there's an easy answer to this. You can quite easily configure your <span class="abbr" title="File Transfer Protocol">FTP</span> server to use OpenSSL encryption, so that username & password, and even data files, are encrypted during transfer. It takes just a few simple steps:

</div>

## Basic Configuration Steps

<div class="level2">

1.  <div class="li">

    Configure <span class="abbr" title="File Transfer Protocol">FTP</span> in XigmaNAS for TLS/SSL.

    </div>

2.  <div class="li">

    Generate Self-Signed Certificate & Private Key.

    </div>

3.  <div class="li">

    Connect with a Secure Client - ie. Filezilla or WinSCP.

    </div>

</div>

## 1. Enable TLS/SSL in FTP Service

<div class="level2">

When you ENABLE the <span class="abbr" title="File Transfer Protocol">FTP</span> Service in XigmaNAS make sure that you ENABLE TLS/SSL so that your Username and Password transfers are encrypted. TLS/SSL ONLY should *NOT* be checked, unless you're 100% sure SFTP will not be used. XigmaNAS uses <a href="http://www.proftpd.org" class="urlextern" rel="ugc nofollow" title="http://www.proftpd.org">ProFTPD</a>, highly configurable <span class="abbr" title="GNU General Public License">GPL</span>-licensed <span class="abbr" title="File Transfer Protocol">FTP</span> server software, <a href="http://www.proftpd.org/localsite/Userguide/linked/userguide.html" class="urlextern" rel="ugc nofollow" title="http://www.proftpd.org/localsite/Userguide/linked/userguide.html">userguide available here</a>.

See – [SUG Section 6.2-FTP-File Transfer Protocol](../ftp-file_transfer_protocol/index.md)

</div>

## 2. Generate Self-Signed Certificate & Private Key

<div class="level2">

In cryptography and computer security, a **self-signed certificate** is an identity certificate that is signed by its own creator. That is, the person that created the certificate also signed off on its legitimacy. By using X.509 PKI schemes, one believes/trusts the certificate by definition.

<div class="plugin_note notetip">

Tip - More details about generating Self-Signed Certificates and Private Keys can be found in [SUG Section 2.6.2-Secure SFTP Configuration](../secure_sftp_configuration/index.md)

</div>

</div>

### Generate Certificate in Windows.

<div class="level3">

If you have <a href="http://wiki.filezilla-project.org/FTPS_using_Explicit_SSL/TLS_howto_%28Server%29" class="urlextern" rel="ugc nofollow" title="http://wiki.filezilla-project.org/FTPS_using_Explicit_SSL/TLS_howto_%28Server%29">Filezilla Server</a> installed you can use the Certificate Generator, or you may want to install <a href="http://www.cygwin.com/" class="urlextern" rel="ugc nofollow" title="http://www.cygwin.com/">CYGWIN</a>, and use OpenSSL to generate the certificate.

</div>

### Generate Certificate in Linux.

<div class="level3">

Use OpenSSL to generate a certificate and private key. The certificate file is stored on your server. You specify a 'lifetime' for the certificate. In the sample command below, it is set for a year (“-days 365”). You will be prompted with a series of questions, which you answer as they appear.

openssl req <span class="re5">-new</span> <span class="re5">-x509</span> <span class="re5">-nodes</span> <span class="re5">-sha1</span> <span class="re5">-days</span> <span class="nu0">365</span> <span class="re5">-newkey</span> rsa:<span class="nu0">1024</span> <span class="sy0">\></span> xigmanaskb.cert

</div>

### Copy & Paste Certificate & Private Key

<div class="level3">

<div class="plugin_note notetip">

Tip - More details about copying and pasting Self-Signed Certificates and Private Keys can be found in [SUG Section 2.6.2-Secure SFTP Configuration](../secure_sftp_configuration/index.md)

</div>

</div>

## 3. Connect with a Secure Client – using FTPES.

<div class="level2">

There are several free programs available that can provide secure connections supporting AUTH TLS / SSL / SFTP.

<div class="table sectionedit10">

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
![documentation setup and user guide ftpes sample](assets/wiki/documentation_setup_and_user_guide_ftpes_sample.png)

Above is a sample FileZilla connection Setup.

------------------------------------------------------------------------

**Thanks to danmero for original <a href="http://www.freenaskb.info/kb/?View=entry&amp;EntryID=284" class="urlextern" rel="ugc nofollow" title="http://www.freenaskb.info/kb/?View=entry&amp;EntryID=284">KnowledgeBase article</a>.**

**Thanks to ldkraemer for original contribution of this section.**

</div>

</div>
