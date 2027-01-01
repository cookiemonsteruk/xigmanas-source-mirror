<div class="dokuwiki export">

# 6.1.1-Services\|CIFS/SMB\|Shares

<div class="level1">

![documentation setup and user guide services cifs shares](assets/wiki/documentation_setup_and_user_guide_services_cifs_shares.png)\

On this page you can create, delete or manage your CIFS/SMB shares. The illustration above shows a previously created, existing share.

Click on the ![documentation setup and user guide basic.add](assets/wiki/documentation_setup_and_user_guide_basic.add.gif) icon to create a new share.

Click on the ![documentation setup and user guide basic.del](assets/wiki/documentation_setup_and_user_guide_basic.del.gif) icon to delete an existing share.

Click on the ![documentation setup and user guide basic.edit](assets/wiki/documentation_setup_and_user_guide_basic.edit.gif) icon to manage an existing share.

<div class="plugin_note noteimportant">

Important - CIFS/SMB shares are created from existing, mounted file systems. Before you create a share you must mount the file system containing the files & directories you expect to share, see [SUG Section 5.6-Mount Point Management](../mount_point_management/index.md).

</div>

</div>

## Shares Add/Edit

<div class="level2">

![documentation setup and user guide services cifs shares edit](assets/wiki/documentation_setup_and_user_guide_services_cifs_shares_edit.png)\

**Name:** The name that will be assigned to the CIFS share.

**Comment:** Here you can add a comment to help describe your XigmaNAS CIFS Shares.

**Path**: This is the path to the storage that is to be shared using CIFS. The format of this is */mnt/storagename*/ where *storagename* is typically the mount point name. Click on the ![documentation setup and user guide basic.picker](assets/wiki/documentation_setup_and_user_guide_basic.picker.png) Button at the end of the Path text box. This will bring up a simple file system browser.

![documentation setup and user guide basic.picker.window](assets/wiki/documentation_setup_and_user_guide_basic.picker.window.png)

In the illustration above we have chosen to share the */sys*/ mount point, we could just as easily pick the */sys/homework*/ directory. Click the desired mount point or directory, then click the “**OK**” Button. The mount point will be added in the Path text box.

<div class="plugin_note notewarning">

Warning - All shares should be created from items ***within or below*** the /mnt/ directory. Sharing a higher path than /mnt or the root (/) file system is not recommended, this compromises security and can result in strange behavior. Please read <span class="abbr" title="Frequently Asked Questions">FAQ</span> [Q: Why is my / file system full?](https://www.xigmanas.com/wiki/doku.php?id=faq:0046) for further details.

</div>

**Read only:** If you check the Read Only box, remote users can only read files from the share. If the Read Only box is not checked, remote users will have full read/write access to the share.

**Browseable:** When enabled this share will be seen in the available list of shares in a net view and in a browse list. If disabled, the share will only be available by explicitly typing the full server path in Windows Explorer or similar file manager.

**Inherit Permissions:** The permissions on new files and directories are governed by create mask and directory mask, but the inherit permissions parameter overrides this.

**Recycle Bin:** When enabled a recycle bin will be created on the share.

**Hide Dot Files:** When enabled files starting with a period (dot) will be hidden.

**Hosts Allow:** Specifies the clients that **have** permission to access shares on the Samba server. Default is blank which is equal to “ALL”. Please see <a href="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html" class="urlextern" rel="ugc nofollow" title="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html">SMB.conf Documentation</a> Hosts Allow parameter for details.

**Hosts Deny:** Specifies client systems that **do not have** permission to access a share. Default is blank which is equal to “NONE”. Please see <a href="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html" class="urlextern" rel="ugc nofollow" title="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html">SMB.conf Documentation</a> Hosts Deny parameter for details.

**Auxilary Parameters:** Please see <a href="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html" class="urlextern" rel="ugc nofollow" title="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html">SMB.conf Documentation</a> for details about parameters that may be used here.

</div>

## Saving & Applying Changes

<div class="level2">

When finished configuring your share, Click the “**ADD**” or “**SAVE**” Button (depending on whether you are creating a new share or managing an existing one) at the bottom of the page to save your changes. This will return you to the “**SETTINGS**” Tab where you will need to click the “**APPLY CHANGES**” Button to write your changes to the XigmaNAS configuration file.

If the CIFS/SMB service is already enabled your share should be immediately available on the network, if not then you should now enable the service.

</div>

</div>
