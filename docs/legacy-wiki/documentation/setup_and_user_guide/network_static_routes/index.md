<div class="dokuwiki export">

# Network\|Static Routes

<div class="level1">

This topic is for advanced user. Normally it is not needed for the most XigmaNAS installations.\

The FreeBSD Handbook describes “Static routes” as follows:\

` For one machine to be able to find another over a network, there must be a mechanism in place to describe how to get from one to the other. This is called routing. A “route” is a defined pair of addresses: a “destination” and a “gateway”. The pair indicates that if you are trying to get to this destination, communicate through this gateway. `

For more information about “Static routes” see the <a href="https://www.freebsd.org/doc/en/books/handbook/network-routing.html" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/doc/en/books/handbook/network-routing.html">FreeBSD Handbook - Chapter 31 Advanced Networking</a>

<div class="plugin_note notetip">

***Usage Example:***

At home I have 2 Internet connections ( 2 different ISP). So I use this feature to connect both networks ( via wlan). The effect is that my XigmaNAS server can access the Internet Gateway from the other Network.\

***Why?***

This give me the possibility to use services on the other Network. For example currently i have mounted a harddisk from another box via iscsi to expand my storage.

Also the other Internet connection is faster so I can faster download files. In my case the XigmaNAS box is used to download and share virus definitions, the FreeBSD source and ports-tree and some other stuff.

</div>

As you see, you are able to manage the routes from here: ![network static-routes](assets/documentation/webgui_interface_and_setup/network_static-routes.png)

Click on the ![basic.add](assets/documentation/webgui_interface_and_setup/basic.add.png) icon to create an entry.

Click on the ![basic.edit](assets/documentation/webgui_interface_and_setup/basic.edit.png) icon to manage an existing entry.

![network static-routes add](assets/documentation/webgui_interface_and_setup/network_static-routes_add.png)

</div>

</div>
