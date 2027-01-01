<div class="dokuwiki export">

# Basic Configuration

<div class="level1">

</div>

## Default login name and password

<div class="level2">

If you can ping another device from the XigmaNAS server, then from another computer on the same subnet, point your Web Browser at the XigmaNAS server IP Address (<a href="http://192.168.8.128" class="urlextern" rel="ugc nofollow" title="http://192.168.8.128">http://192.168.8.128</a> in this example) You should be presented with a login/password dialogue box like that shown here.

![web gui auth](assets/documentation/setup_and_user_guide/web_gui_auth.png)

At the login/password dialogue Enter:

1.  <div class="li">

    Default Username is admin

    </div>

2.  <div class="li">

    The default password is xigmanas

    </div>

3.  <div class="li">

    Select OK

    </div>

<div class="plugin_note noteclassic">

The XigmaNAS team strongly recommend that the default Username and Password be changed before putting XigmaNAS into production.

</div>

You should be presented with the XigmaNAS Web <span class="abbr" title="Graphical User Interface">GUI</span> System Status page as shown on the next page. The currently loaded version of XigmaNAS is displayed on this page as well as other useful information.

</div>

## WebGUI Layout

<div class="level2">

XigmaNAS web pages are configured with the Navigation Tree in the Left-Hand side of the page and the Display and Data entry area to the right of the Navigation Tree.

The XigmaNAS Hostname is displayed on this and all other XigmaNAS WebGUI pages. This is useful when more than one XigmaNAS will be administered.

<div class="plugin_note noteclassic">

The XigmaNAS hostname can be administered on the General setup page.

</div>

![documentation setup and user guide basic.main](assets/wiki/documentation_setup_and_user_guide_basic.main.png)

Within the Display and Data Entry areas of WebGUI pages, some displays have additional controls such as those shown here:

1.  <div class="li">

    ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.gif) - controls Adding another element

    </div>

2.  <div class="li">

    ![documentation setup and user guide basic.del](assets/wiki/documentation_setup_and_user_guide_basic.del.gif) - controls deleting or Removing an element

    </div>

3.  <div class="li">

    ![documentation setup and user guide basic.edit](assets/wiki/documentation_setup_and_user_guide_basic.edit.gif) - permits the user to Edit the attributes of an element.

    </div>

</div>

## Default login name and password for Console/SSH administration (Advanced)

<div class="level2">

The system will ask for a login username and then hit enter, it will ask again for a password like shown below.

![console shell auth](assets/documentation/setup_and_user_guide/console_shell_auth.png)

At the login/password prompts Enter:

1.  <div class="li">

    Default Username is root

    </div>

2.  <div class="li">

    The default password is xigmanas

    </div>

3.  <div class="li">

    Press \[Enter\]

    </div>

</div>

## Console Menu Layout

<div class="level2">

![console menu](assets/documentation/setup_and_user_guide/console_menu.png)

The Console Menu is self explanatory here, just select a \# and press \[Enter\], then follow further dialog instructions if any.

<div class="plugin_note noteclassic">

The Console Menu is not presented under SSH by default, but it can be called directly with the command \`/etc/rc.initial\` like shown below.

</div>

Last login: Sun Apr 12 10:37:15 2020\
Welcome to XigmaNAS!\
xigmanas: \~# /etc/rc.initial\
\
Console Menu\
------------\
1) Configure Network Interfaces    10) Configure Hosts Allow for WebGUI\
2) Configure Network IP Address    11) Restart WebGUI\
3) Reset WebGUI Password           12) Restart WebGUI, force HTTP on port 80\
4) Reset to Factory Defaults       20) Console Keyboard Map\
5) Ping Host                   \
6) Shell\
7) Reboot Server\
8) Shutdown Server\
\
Enter a number:

</div>

</div>
