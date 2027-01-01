<div class="dokuwiki export">

# Services\|RSYNC\|Server\|Settings

<div class="level1">

When setting up an rsync server XigmaNAS daemonises RSYNC. A client machine then connects to RSYNC daemon and issues commands to either copy files from the cline to the server or from the server to the client.

The server sets up directories as modules, which can have their own permissions and security as well as their own path. A module can have subdirectories.

The only parameters that are necessary on the server are default user (each module has its own user) and port. For most usages the port can be safely left at the default value of 873.

The MoTD is a simple message that appears on the clients machine at the beginning of the transfer.

Auxiliary parameters can also be used in accordance with <a href="https://www.freebsd.org/cgi/man.cgi?query=rsyncd.conf&amp;apropos=0&amp;sektion=5&amp;manpath=FreeBSD+10.2-RELEASE+and+Ports&amp;arch=default&amp;format=html" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=rsyncd.conf&amp;apropos=0&amp;sektion=5&amp;manpath=FreeBSD+10.2-RELEASE+and+Ports&amp;arch=default&amp;format=html">rsyncd.conf man page</a>

![services rsync server settings](assets/documentation/setup_and_user_guide/services_rsync_server_settings.png)

1.  <div class="li">

    [Services|RSYNC|Server](../services_rsync_server/index.md)

    </div>

2.  <div class="li">

    [Services|RSYNC|Server|Modules](../services_rsync_server_modules/index.md)

    </div>

</div>

</div>
