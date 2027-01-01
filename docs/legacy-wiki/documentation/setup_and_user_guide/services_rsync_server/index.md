<div class="dokuwiki export">

# Rsync Server

<div class="level1">

An Rsync server runs as a daemon to which a client connects. The client can copy files from the client to the server or from the server to the client. The protocol connecting the two machine is RSYNC over TCP.

Rsync supports incremental copies of directories and subdirectories, making it very useful fro backups.

A client connecting to the server has the format

\#rsync username@XigmaNAS.domain::

Returns the message of the day and a list of the rsync modules followed by each modules description

\#rsync username@XigmaNAS.domain:

Returns a directory listing of username home directory

\#rsync -a -v /local_directory username@XigmaNAS_Hostname.domain::Rsync_Module

Synchronises Rsync_Module with the local directory (copies new files from local to server)

\#rsync -a -v username@XigmaNAS_Hostname.domain::Rsync_Module /local_directory 

Synchronises local directory with the Rsync_Module(copies new files from server to local)

rsync - client command:

- <div class="li">

  -a - archive (recursive, support symlinks, preserve permissions, preserve group, preserve modification times)

  </div>

- <div class="li">

  -v - verbose

  </div>

- <div class="li">

  :: - indicates that it is an rsync module. This is important, a single “:” will not work

  </div>

Rsync_Module is the name given to the remote directory in the - see Rsync Module

For more information on the rsync client see the <a href="https://www.freebsd.org/cgi/man.cgi?query=rsync&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE+and+Ports&amp;arch=default&amp;format=html" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=rsync&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE+and+Ports&amp;arch=default&amp;format=html">freeBSD rsync man page</a>

To configure the rsync server:

1.  <div class="li">

    [Services|RSYNC|Server|Settings](../services_rsync_server_settings/index.md)

    </div>

2.  <div class="li">

    [Services|RSYNC|Server|Modules](../services_rsync_server_modules/index.md)

    </div>

</div>

</div>
