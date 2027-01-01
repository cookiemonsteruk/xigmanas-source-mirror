<div class="dokuwiki export">

# Services\|Webserver

<div class="level1">

![services webserver](assets/documentation/webgui_interface_and_setup/services_webserver.png)

<div class="table sectionedit2">

| Setting: | Form: | Options: |
|----|----|----|
| Protocol | toggle | HTTP or HTTPS |
| Port | numeric field | If blank, will use port 80 for HTTP, 443 for HTTPS, otherwise another port of your choosing |
| Document root | text field or browse | the absolute path to the location where files should be served from (starting from root) |
| Authentication | check box | if enabled requires users to have WebGUI access in order to access files |
| Directory listing | check box | if enabled, directories with no index will display a directory instead of returning a failure/refusal |
| Auxiliary parameters | text area | optional extra parameters to pass to the webserver. <a href="http://redmine.lighttpd.net/wiki/lighttpd" class="urlextern" rel="ugc nofollow" title="http://redmine.lighttpd.net/wiki/lighttpd">http://redmine.lighttpd.net/wiki/lighttpd</a> for more info. |

</div>

\*Some users wants to have a access log of the webservice

add this to Auxiliary parameters to load and start the module:

server.modules += ( “mod_accesslog” )

now add also this line with your pad where the access.log will be made:

accesslog.filename = “/mnt/ufs-data/log/www/access.log”

Here below we see an overview of WebDAV.

![services webserver webdav](assets/documentation/webgui_interface_and_setup/services_webserver_webdav.png)

![services webserver webdav add](assets/documentation/webgui_interface_and_setup/services_webserver_webdav_add.png)

</div>

</div>
