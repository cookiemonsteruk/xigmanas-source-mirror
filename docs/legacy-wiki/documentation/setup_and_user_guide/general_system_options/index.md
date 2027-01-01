<div class="dokuwiki export">

# System\|General Setup

<div class="level1">

![documentation setup and user guide sysgen](assets/wiki/documentation_setup_and_user_guide_sysgen.png)

Using the Drop Down Navigation Menu on the top of the page, below the XigmaNAS logo, click “**SYSTEM**” then select “**GENERAL**”. On this page you can configure and maintain very important settings for your server.

</div>

## Hostname

<div class="level2">

![documentation setup and user guide sysgen host](assets/wiki/documentation_setup_and_user_guide_sysgen_host.png)

**Hostname**: Lets you set the name for your server that will be seen by <a href="https://en.wikipedia.org/wiki/Domain_Name_System" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/Domain_Name_System">DNS</a> and \*nix type systems.\
**Domain**: Lets you set the domain portion of your server name that will be used by <a href="https://en.wikipedia.org/wiki/Domain_Name_System" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/Domain_Name_System">DNS</a>.

</div>

## DNS Settings

<div class="level2">

![documentation setup and user guide sysgen dns](assets/wiki/documentation_setup_and_user_guide_sysgen_dns.png)

<a href="https://en.wikipedia.org/wiki/Domain_Name_System" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/Domain_Name_System">DNS</a> server settings are required to for XigmaNAS to connect to Internet services and servers by name instead of <a href="https://en.wikipedia.org/wiki/Internet_Protocol" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/Internet_Protocol">IP</a> address, like NTP time servers or to ping other network devices by name.

Up to two <a href="https://en.wikipedia.org/wiki/Domain_Name_System" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/Domain_Name_System">DNS</a> servers may be configured on this page. A reboot is not required when changing the <span class="abbr" title="Domain Name System">DNS</span> settings.

**<a href="https://en.wikipedia.org/wiki/IPv4" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/IPv4">IPV4</a> <span class="abbr" title="Domain Name System">DNS</span> servers**: Allows you to set the addresses of two <span class="abbr" title="Domain Name System">DNS</span> servers. Usually your <a href="https://en.wikipedia.org/wiki/ISP" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/ISP">ISP</a> or Network Administrator will provide this information to you.

**<a href="https://en.wikipedia.org/wiki/IPv6" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/IPv6">IPV6</a> <span class="abbr" title="Domain Name System">DNS</span> servers**: Allows you to set the addresses of two <span class="abbr" title="Domain Name System">DNS</span> servers. Usually your <a href="https://en.wikipedia.org/wiki/ISP" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/ISP">ISP</a> or Network Administrator will provide this information to you.

<div class="plugin_note noteclassic">

Note - **IPV4 <span class="abbr" title="Domain Name System">DNS</span> servers** should always be available for configuration since IPV4 is enabled in NAS4Free by default. **IPV6 <span class="abbr" title="Domain Name System">DNS</span> servers** will not be available to configure unless you have enabled IPV6 in your <span class="abbr" title="Local Area Network">LAN</span> settings. IPV6 is not enabled by default.

</div>

</div>

## Changing WebGUI Access Default Settings

<div class="level2">

![documentation setup and user guide sysgen webgui](assets/wiki/documentation_setup_and_user_guide_sysgen_webgui.png)

</div>

### WebGUI User Name

<div class="level3">

**Username**: This is the Username you will be required to enter when logging into the WebGUI.

<div class="plugin_note noteclassic">

<div class="table sectionedit6">

|                   |          |
|-------------------|----------|
| Default Username: | admin    |
| Default Password: | xigmanas |

</div>

\*Changing the WebGUI Username ***will not*** modify the system root account Username.

</div>

</div>

### WebGUI Protocol and Port

<div class="level3">

**Protocol**: This is the method our browser and XigmaNAS will use to communicate so you can access the WebGUI. Use the Drop Down Menu to change the protocol to <a href="https://en.wikipedia.org/wiki/HTTPs" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/HTTPs">HTTPS</a> if you require a higher level of security when accessing the WebGUI.

<div class="plugin_note noteclassic">

Note - The default protocol is <a href="https://en.wikipedia.org/wiki/HTTP" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/HTTP">HTTP</a>.

</div>

**Port**: Allows you to change the default port for accessing the WebGUI.

You can change the WebGUI protocol from the default HTTP on port 80 to the alternate and more secure HTTPS on port 443. Either port (80 or 443 are configurable).

<div class="plugin_note noteimportant">

Important - If you are also going to use the XigmaNAS Webserver make sure you do not use the same port as the WebGUI.

You must reboot XigmaNAS when you change the WebGUI Protocol.

</div>

</div>

### Certificate and Private Key

<div class="level3">

**Certificate**: If you use the HTTPS protocol, XigmaNAS will automatically enter a default <a href="https://en.wikipedia.org/wiki/X.509" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/X.509">x.509 certificate</a> for you. If you want to get your own certificate you can paste it here.

**Private Key**: If you use the HTTPS protocol, XigmaNAS will automatically enter a default <a href="https://en.wikipedia.org/wiki/RSA" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/RSA">RSA private key</a> for you. If you want to create your own private key you can paste it here.

<div class="plugin_note noteclassic">

Note - These settings will only be available if you are using the HTTPS protocol to access the WebGUI. They are required to provide security.

</div>

</div>

### Hosts Allow

<div class="level3">

Leaving this entry blank and will allow connection only from the subnet defined for the <span class="abbr" title="Local Area Network">LAN</span> interface. This is a sensible security precaution in most cases.

For connection from outside of this subnet, for instance to connect to the XigmaNAS server from a VPN, the IP address of the client or the subnet used by the client should be entered here.

</div>

### Language

<div class="level3">

**Language**: Use the Drop Down Menu to select your preferred language for the WebGUI.

</div>

## Date and Time

<div class="level2">

![documentation setup and user guide sysgen time](assets/wiki/documentation_setup_and_user_guide_sysgen_time.png)

**Time Zone**: Use the Drop Down Menu to select your time zone.

**System Time**: Used to manually set the system date and time. You can enter it in the proper format or click the “**CALENDAR**” icon to do it graphically.

**Enable NTP**: Click the box if you want XigmaNAS to update its date and time automatically via <a href="https://en.wikipedia.org/wiki/Network_Time_Protocol" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/Network_Time_Protocol">NTP</a>.

**NTP Time Server**: XigmaNAS uses <a href="https://www.pool.ntp.org/" class="urlextern" rel="ugc nofollow" title="https://www.pool.ntp.org/">pool.ntp.org</a> by default but you can change this to any valid, nearby NTP server of your choice.

**Time Update Interval**: Set the number of minutes between time synchronizations.

<div class="plugin_note noteclassic">

Note - **NTP Time Server** and **Time Update Interval** settings will not be available if NTP is not enabled.

</div>

Remember to click the “**SAVE**” button before navigating away from the page if you want your changes to take effect.

</div>

</div>
