<div class="dokuwiki export">

# Disks\|ZFS\|Snapshots\|Snapshot

<div class="level1">

This page lists your current snapshots, and let you create more snapshots. ![disks zfs snapshot snapshot overview](assets/documentation/webgui_interface_and_setup/disks_zfs_snapshot_snapshot_overview.png)

Click on the ![basic.add](assets/documentation/webgui_interface_and_setup/basic.add.png) icon to create a new snapshot.

</div>

## Disks\|ZFS\|Snapshots\|Snapshot\|Add

<div class="level2">

![disks zfs snapshot snapshot add](assets/documentation/webgui_interface_and_setup/disks_zfs_snapshot_snapshot_add.png) On this screen, Path is the pool, dataset, or volume to snapshot. Name is the identifier of what the snapshot is.

If **Recursive** is checked, it will make a snapshot of the target and any children simultaneously.

<div class="plugin_note noteclassic">

A recursive snapshot is actually individual snapshots of the target and the children individually, but with the same name. For example, a recursive snapshot of pool “*dwarf*” with children *dwarf/blanky*, *dwarf/blanky-sparse*, and *dwarf/testy* with name “test” will make snapshots *dwarf@test*, *dwarf/blanky@test*, *dwarf/blanky-sparse@test*, *dwarf/testy@test* ![recursive snapshot example](assets/documentation/setup_and_user_guide/recursive_snapshot_example.png)

</div>

</div>

</div>
