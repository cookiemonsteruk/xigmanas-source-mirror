<div class="dokuwiki export">

# Users and Groups

<div class="level2">

Users and groups in XigmaNAS follow the Unix/POSIX model of permissions, instead of the windows model of “rights”. Sometimes this is confusing for users that come from a windows background.

<a href="http://cnl.web.arizona.edu/unixintro.htm#ownership" class="urlextern" rel="ugc nofollow" title="http://cnl.web.arizona.edu/unixintro.htm#ownership">This guide</a> is a good start for getting familiar with Unix/POSIX users/groups and the related permission schemes.

</div>

## Access\|Groups\|Add

<div class="level3">

This screen allows you to create groups for purposes of your own choosing. Each group consists of a group name, numeric group ID (GID), and an optional description.

![access groups](assets/documentation/setup_and_user_guide/access_groups.png)

</div>

## Access\|Users\|Add

<div class="level3">

This screen allows you to create users.

![setup user](assets/documentation/setup_and_user_guide/setup_user.png)

Each user account consists of:

- <div class="li">

  Username

  </div>

- <div class="li">

  Full name (optional)

  </div>

- <div class="li">

  Password

  </div>

- <div class="li">

  Numeric user ID (or UID)

  </div>

- <div class="li">

  Login shell (many users choose bash, accounts that shouldn't have shell access use “nologin”)

  </div>

- <div class="li">

  Primary group

  </div>

- <div class="li">

  Secondary group(s) (optional)

  </div>

- <div class="li">

  Home directory

  </div>

Additionally, the user can be permitted/denied access to the “user portal” (somewhat restricted form of the WebGUI)

</div>

</div>
