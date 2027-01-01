<div class="dokuwiki export">

# Link Aggregation and Failover

<div class="level1">

XigmaNAS supports diffrent Link Aggregation and Failover settings.\

![documentation setup and user guide network interfacemanagement lagg edit](assets/wiki/documentation_setup_and_user_guide_network_interfacemanagement_lagg_edit.png)

This is a Topic for Advanced user. Here we refer to <a href="https://www.freebsd.org/cgi/man.cgi?query=lagg&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE+and+Ports&amp;arch=default&amp;format=html" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=lagg&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE+and+Ports&amp;arch=default&amp;format=html">lagg manpage</a> of the FreeBSD project.\
Also see:\
<a href="http://en.wikipedia.org/wiki/Link_aggregation" class="urlextern" rel="ugc nofollow" title="http://en.wikipedia.org/wiki/Link_aggregation">Link aggregation</a> on Wikipedia.org

\[…\]extract

   failover     Sends traffic only through the active port.  If the master\
      port becomes unavailable, the next active port is used.  The\
      first interface added is the master port; any interfaces\
      added after that are used as failover devices.

   lacp     Supports the IEEE 802.1AX (formerly 802.3ad) Link Aggrega-\
      tion Control Protocol (LACP) and the Marker Protocol.  LACP\
      will negotiate a set of aggregable links with the peer in to\
      one or more Link Aggregated Groups.  Each LAG is composed of\
      ports of the same speed, set to full-duplex operation.  The\
      traffic will be balanced across the ports in the LAG with\
      the greatest total speed, in most cases there will only be\
      one LAG which contains all ports.  In the event of changes\
      in physical connectivity, Link Aggregation will quickly con-\
      verge to a new configuration.

   loadbalance  Balances outgoing traffic across the active ports based on\
      hashed protocol header information and accepts incoming\
      traffic from any active port.  This is a static setup and\
      does not negotiate aggregation with the peer or exchange\
      frames to monitor the link.  The hash includes the Ethernet\
      source and destination address, and, if available, the VLAN\
      tag, and the IP source and destination address.

   roundrobin   Distributes outgoing traffic using a round-robin scheduler\
      through all active ports and accepts incoming traffic from\
      any active port.  Using roundrobin mode can cause unordered\
      packet arrival at the client.  Throughput might be limited\
      as the client performs CPU-intensive packet reordering.

   none     This protocol is intended to do nothing: it disables any\
      traffic without disabling the lagg interface itself.

</div>

</div>
