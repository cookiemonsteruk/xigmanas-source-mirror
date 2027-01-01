<div class="dokuwiki export">

# Network Settings

<div class="level1">

The following additional Network configurations are not mandatory for the operation of XigmaNAS, but may be required in some network configurations.

</div>

## Ethernet Interface properties

<div class="level2">

To configure advanced interface properties, go to the Network <span class="abbr" title="Local Area Network">LAN</span> Management page:

![documentation setup and user guide net.lan.edit](assets/wiki/documentation_setup_and_user_guide_net.lan.edit.png)

On this page you can configure IP addressing type: DHCP or static. Note: If you use DHCP the Gateway will be provided by your DHCP server. *If you are not using DHCP you must set the Gateway manually* and this should have been done during the initial server configuration at the console. In both situations(Static or DHCP) you must set the <span class="abbr" title="Domain Name System">DNS</span> manually.

MTU size: Useful for enabling Jumbo frame support (if your NIC support it). You can check if your NIC card supports jumbo frame from this web site (FreeBSD manpage): <a href="http://www.freebsd.org/cgi/man.cgi" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi">http://www.freebsd.org/cgi/man.cgi</a> Just enter your interface name (go on the Interface: Assign page for display the name of your card: fxp for example).

</div>

## Additional Ethernet interfaces

<div class="level2">

In addition to the <span class="abbr" title="Local Area Network">LAN</span> interface, additional Ethernet Interfaces can be defined, if required. This can be either wired Ethernet interface or Wireless interfaces. See section 5.2.3 for more information relating to wireless <span class="abbr" title="Local Area Network">LAN</span> interfaces.

The additional interfaces may be used to administer XigmaNAS or to access the shares, so it can be a useful redundant interface to XigmaNAS for either function.

The additional Ethernet Interface can be within the existing <span class="abbr" title="Local Area Network">LAN</span> subnet or on a completely different subnet depending on your networks configuration. Where the additional interface is on a different subnet to that of the <span class="abbr" title="Local Area Network">LAN</span> interface, additional static routes may be required to facilitate connections to the other subnet, for example, the other subnet’s gateway and beyond.

Before adding an additional Ethernet Interface to XigmaNAS, ensure that the additional interfaces are installed when XigmaNAS is booted.

To add an additional interface, go to the Interfaces (assign) page. If your additional Ethernet interface is recognised, you will have a ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.gif) alongside the standard display, as shown below. If you do not have a ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.gif) on this display, your interface is either not correctly installed or not recognised by XigmaNAS.

![documentation setup and user guide net.lan.add](assets/wiki/documentation_setup_and_user_guide_net.lan.add.png)

Clicking on the ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.gif) to add the additional Interface called OPT1.

![documentation setup and user guide net.lan.assign](assets/wiki/documentation_setup_and_user_guide_net.lan.assign.png)

OPT1 is the default name of the interface, and this can be customized. Once OPT1 is configured you will notice an additional level under Interfaces (assign) called OPT1.

Click Save and reboot XigmaNAS to ensure the additional interface is recognised. You can reboot XigmaNAS via the Diagnostics/Reboot System page.

Once XigmaNAS is again operational, you can configure the OPT1 interface and rename it to something more relevant to your network.

As per the display shown below, Click the Enable Optional 1 interface check box.

- <div class="li">

  Enter a description for the interface.

  </div>

- <div class="li">

  Enter the IP Address and Subnet for the Interface and click Save.

  </div>

- <div class="li">

  Change the MTU size if you need/want to. We recommend leaving this blank unless you know what you are doing and have a requirement to change the MTU size.

  </div>

- <div class="li">

  This new Interface name in the Navigation Tree and other displays like ping/traceroute, etc will be updated.

  </div>

A reboot is not required.

![documentation setup and user guide net.opt.edit](assets/wiki/documentation_setup_and_user_guide_net.opt.edit.png)

Security Note on additional interfaces: XigmaNAS does not provide any routing between Ethernet interfaces, so any potential security risks of ‘joining’ two networks via XigmaNAS should be limited. But, there is always the potential for virus infected files stored on XigmaNAS to be accessible from either network, and so, it is important that a current and up to date anti-virus application is able to scan all files stored on XigmaNAS, from time to time. Is not a case of viruses ‘jumping’ from one network to another, its more likely that a user on one network will save a file on XigmaNAS and then that is access by another user on the other network.

</div>

## Static Routes

<div class="level2">

In most <span class="abbr" title="Local Area Network">LAN</span> environments, a single <span class="abbr" title="Local Area Network">LAN</span> interface will be used (the <span class="abbr" title="Local Area Network">LAN</span> interface) and its default gateway will provide the interface to other networks. Where multiple <span class="abbr" title="Local Area Network">LAN</span> interfaces are configured in XigmaNAS, then additional static routes may be needed in XigmaNAS to permit network traffic to the other networks. Note: This configuration is usually not required unless you have to direct traffic from one subnet via another.

In the example below the interface ‘LAN’ has the IP Address of 192.168.80.130 and its default gateway is 192.168.80.254, my Internet router. I have another router with a local address of 192.168.80.2 that is connect to another network (10.1.1.0/24). In order for XigmaNAS to direct traffic to the 10.1.1.0/24 network, a static route is configured directing any 10.1.1.0/24 traffic to the 192.168.80.2 (local router to its remote network) via the <span class="abbr" title="Local Area Network">LAN</span> NIC.

![documentation setup and user guide net.static.routes](assets/wiki/documentation_setup_and_user_guide_net.static.routes.png)

</div>

</div>
