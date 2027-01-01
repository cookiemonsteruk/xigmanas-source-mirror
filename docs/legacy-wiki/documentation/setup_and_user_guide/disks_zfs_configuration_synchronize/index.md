<div class="dokuwiki export">

# Disks\|ZFS\|Configuration\|Synchronize

<div class="level1">

This page gives an overview of the zfs state and settings. More important, this page allows you easy to synchronize the state of your pool(s) into the WebGUI and configuration. Unchecking some of the checkboxes, you can deny the WebGUI updates on some of that detail. Though, I don't know why you'd want to do that.

Notice the 3 check boxes at the bottom: ![disks zfs configuration synchronize-options](assets/documentation/webgui_interface_and_setup/disks_zfs_configuration_synchronize-options.png)

The first checkbox, lets you keep (checked) or discard (unchecked) the current autosnapshot configuration. If datasets or volumes have been renamed, moved or destroyed, autosnapshots may reference things that no longer exist.

The second checkbox, if checked will populate [Disks|Management](../disks_management/index.md) with the devices used by your pools and other associated vdevs. There is little reason to uncheck this.

The third checkbox, if checked will change the Filesystem value on [Disks|Management](../disks_management/index.md) for drives used in vdevs to “ZFS Storage Device”. If some of your drives are partitioned to multiple partitions and the whole drive isn't ZFS, you may not want this behavior. Otherwise, there should be no harm in leaving it checked.

</div>

</div>
