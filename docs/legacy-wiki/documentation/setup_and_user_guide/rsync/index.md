<div class="dokuwiki export">

# RSYNC

<div class="level2">

Terms as used in XigmaNAS rsync Graphical User Interface (<span class="abbr" title="Graphical User Interface">GUI</span>):

- <div class="li">

  rsync - unless specifically mentioned, this is purely in reference to how XigmaNAS <span class="abbr" title="Graphical User Interface">GUI</span> uses rsync (in other words, the rsync <span class="abbr" title="Graphical User Interface">GUI</span> in the XigmaNAS <span class="abbr" title="Graphical User Interface">GUI</span>) and NOT the rsync executable itself (which is still accessible through the Command Line Interface (CLI)).

  </div>

- <div class="li">

  Local - your XigmaNAS system. If you have more than one XigmaNAS system, it's the one you are reading the word “local” on.

  </div>

- <div class="li">

  Remote - any other system but your local system.

  </div>

- <div class="li">

  Source - where the files you wish to rsync are coming FROM. TYPICALLY but not always it's the local system you wish to backup files to (it's the NAS after all).

  </div>

- <div class="li">

  Destination - where the files you wish to rsync are going TO. TYPICALLY but not always it's the remote system files you wish to backup.

  </div>

- <div class="li">

  Server tab - the place where the rsync “service” (not deamon(? Need help with this)) is started with the accompanying port as well as the place to create modules.

  </div>

- <div class="li">

  Modules tab - they are destination folder(s) complete with access controls. TYPICALLY but not always they are on the local system.

  </div>

- <div class="li">

  Client tab - the place to create rsync jobs.

  </div>

- <div class="li">

  Local tab - the place to create rsync jobs within the local system.

  </div>

It's confusing as chaos what the rsync (the executable, not the rsync <span class="abbr" title="Graphical User Interface">GUI</span> in the XigmaNAS <span class="abbr" title="Graphical User Interface">GUI</span>) server and client is. As pertaining to rsync itself (not the rsync <span class="abbr" title="Graphical User Interface">GUI</span> in the XigmaNAS <span class="abbr" title="Graphical User Interface">GUI</span>), a server and client can be both sender (source of files) and receiver (destination of files). In XigmaNAS this is locked down a bit:

- <div class="li">

  Under the server tab, there is a “service” to enable which must be done to link remote rsyncs to the expected port. Obviously the ports must match between the local and remote rsyncs that are used. There is also the modules tab.

  </div>

- <div class="li">

  Under the modules tab, there are modules (destination folder(s)) to add. Overall this kind of defines the rsync server <span class="abbr" title="Graphical User Interface">GUI</span> is used to enable and create local destination folder(s).

  </div>

- <div class="li">

  Under the client tab, there are rsync jobs to create. Here you can create rsync jobs with local destinations and remote sources. NOTE: Although the words local and destination are linked as well as remote and source are linked in the <span class="abbr" title="Graphical User Interface">GUI</span>, any paths can be entered in these text boxes that could make a local and remote either source or destination. Also there is a reverse direction option. I suggest NOT utilizing these configurations (unless you specifically know what you are doing) as XigmaNAS rsync <span class="abbr" title="Graphical User Interface">GUI</span> would be even more confusing.

  </div>

- <div class="li">

  Under the local tab, there are more rsync jobs to create. Here you can create rsync jobs with local destinations and sources. Almost the same options as in the client tab, the same NOTE applies except there is no reverse direction option.

  </div>

Hope this helps!

</div>

# Server

<div class="level2">

RSYNC is a multi-platform incremental copy over network utility that can be used for backup. If you want to backup some of your files regularly, it’s the protocol to use: The incremental sync process permits a copy of the differences in the files across the link, from the last backup.

There are some tools under windows that support RSYNC:

- <div class="li">

  DeltaCopy ( <a href="http://www.aboutmyip.com/AboutMyXApp/DeltaCopy.jsp" class="urlextern" rel="ugc nofollow" title="http://www.aboutmyip.com/AboutMyXApp/DeltaCopy.jsp">http://www.aboutmyip.com/AboutMyXApp/DeltaCopy.jsp</a>)

  </div>

- <div class="li">

  NasBackup (<a href="http://www.nasbackup.com" class="urlextern" rel="ugc nofollow" title="http://www.nasbackup.com">http://www.nasbackup.com</a>) is an open source backup solution. It is a high-performance, enterprise-grade system for backing up MS Windows desktop PCs, laptops and servers to network disks.

  </div>

[Services|RSYNC|Server](../services_rsync_server/index.md)

</div>

# Client

<div class="level2">

This option permits you to synchronize files between a XigmaNAS ‘server” and one or more NAS4Free ‘client’.

On the XigmaNAS ‘server’, you must just enable RSYNCD Server (with ‘read only’ box to “No”).

On the XigmaNAS ‘client’: Click on the ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.png) icon for add a new client entry and:

1.  <div class="li">

    Select your local configured share. Warning it will be the ‘destination’ share

    </div>

2.  <div class="li">

    Enter the Remote Share name configured on the RSYNCD Server

    </div>

3.  <div class="li">

    Enter the IP address of the RSYNCD Server

    </div>

4.  <div class="li">

    Set the synchronisation time

    </div>

At the given time, the XigmaNAS ‘client’ will do a rsync (incremental copy) from the NAS4Free ‘client’ share to the XigmaNAS ‘server’ share. You can check the detected share name of the RSYNCD Server configured by using the Diagnostics: Information: RSYNC Client page.

[Services|RSYNC|Client](../services_rsync_client/index.md)

</div>

# Local

<div class="level2">

It’s the same as ‘client’ but with local share only. Very useful for local backup “drive to drive” can be an alternative solution for drives mirroring.

<div class="plugin_note noteclassic">

If you change the rsync user on Web <span class="abbr" title="Graphical User Interface">GUI</span> you must restart(disable/enable) this service for changes to take effect.

</div>

[Services|RSYNC|Local](https://www.xigmanas.com/wiki/doku.php?id=documentation:setup_and_user_guide:services_rsync_local)

</div>

</div>
