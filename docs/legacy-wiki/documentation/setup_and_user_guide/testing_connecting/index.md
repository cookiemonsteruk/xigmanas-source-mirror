<div class="dokuwiki export">

# Testing the TFTP Server

<div class="level1">

Enabling and configuring the TFTP daemon is detailed in [SUG Section 6.3-Services TFTP](../services_tftp/index.md).

On XigmaNAS, you can test whether the TFTP server is running with the netstat command. If it isn't running there will be no response:

<span class="co4">xigmanas:\~# </span><span class="kw2">netstat</span> <span class="re5">-a</span> <span class="sy0">\|</span> <span class="kw2">grep</span> tftp\
<span class="co4">xigmanas:\~#</span>

If it is running you will see something like the following:

<span class="co4">xigmanas:\~# </span><span class="kw2">netstat</span> <span class="re5">-a</span> <span class="sy0">\|</span> <span class="kw2">grep</span> tftp\
udp6 <span class="nu0">0</span> <span class="nu0">0</span> <span class="sy0">\*</span>.tftp <span class="sy0">\*</span>.<span class="sy0">\*</span>\
udp4 <span class="nu0">0</span> <span class="nu0">0</span> <span class="sy0">\*</span>.tftp <span class="sy0">\*</span>.<span class="sy0">\*</span>\
<span class="co4">xigmanas:\~#</span>

</div>

## Connecting to the TFTP Server

<div class="level2">

If you want to connect to your server remotely from a client, you can try these commands:

<span class="co4">you@windowspc:\~\$ </span>tftp Your_XigmaNAS_IP_Address\
tftp<span class="sy0">\></span> status\
Connected to Your_XigmaNAS_IP_Address .\
Mode: netascii Verbose: off Tracing: off\
Rexmt-interval: <span class="nu0">5</span> seconds, Max-timeout: <span class="nu0">25</span> seconds\
tftp<span class="sy0">\></span> quit\
<span class="co4">you@windowspc:\~\$</span>

Ref: <a href="https://www.freebsd.org/cgi/man.cgi?query=tftp&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE&amp;format=html" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=tftp&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE&amp;format=html">TFTP Client Man page</a>.

</div>

</div>
