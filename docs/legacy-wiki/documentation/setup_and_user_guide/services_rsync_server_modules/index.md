<div class="dokuwiki export">

# Services\|Rsync\|Server\|Modules

<div class="level1">

Shows summary of the currently configured modules

- <div class="li">

  Name : Name of the module (the modulename follwing :: in the client)

  </div>

- <div class="li">

  Path : The path associated with the module name. Note that the module name ins the root of the share

  </div>

- <div class="li">

  Comment : this comment is displayed next to the module name when clients obtain a list of available modules.

  </div>

- <div class="li">

  List : this indicates the the module name is listed when the client issues “#rsync username@XigmaNAS.domain::”

  </div>

- <div class="li">

  Access mode : lists whether its is a read only (ro), write only (wo) or, read write (rw) share

  </div>

![services rsync server modules](assets/documentation/setup_and_user_guide/services_rsync_server_modules.png)

</div>

## Services\|Rsync\|Server\|Module\|Add

<div class="level2">

- <div class="li">

  Maximum Connections: Specify maximum number of simultaneous connections.Any clients connecting when the maximum has been reached will receive a message telling them to try later.

  </div>

- <div class="li">

  User ID: This parameter specifies the user name or user ID that file transfers to and from that module should take place as when the daemon was run as root. In combination with the “gid” parameter this determines what file permissions are available.

  </div>

- <div class="li">

  Group ID: This parameter specifies the group name or group ID that file transfers to and from that module should take place as when the daemon was run as root. This complements the “uid” parameter.

  </div>

- <div class="li">

  Hosts Allow: This parameter allows you to specify a list of patterns that are matched against a connecting clients hostname and IP address. If none of the patterns match then the connection is rejected.

  </div>

- <div class="li">

  Hosts Deny: This parameter allows you to specify a list of patterns that are matched against a connecting clients hostname and IP address. If the pattern matches then the connection is rejected.

  </div>

- <div class="li">

  Auxiliary Parameters: For further options see <a href="https://www.freebsd.org/cgi/man.cgi?query=rsyncd.conf&amp;sektion=5&amp;apropos=0&amp;manpath=FreeBSD+11.2-RELEASE+and+Ports" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=rsyncd.conf&amp;sektion=5&amp;apropos=0&amp;manpath=FreeBSD+11.2-RELEASE+and+Ports">rsyncd.conf man page</a>

  </div>

![services rsync server module add](assets/documentation/setup_and_user_guide/services_rsync_server_module_add.png)

- <div class="li">

  [Services|RSYNC](../rsync/index.md)

  </div>

- <div class="li">

  [Services|RSYNC|Server](../services_rsync_server/index.md)

  </div>

- <div class="li">

  [Services|RSYNC|Server|Settings](../services_rsync_server_settings/index.md)

  </div>

</div>

</div>
