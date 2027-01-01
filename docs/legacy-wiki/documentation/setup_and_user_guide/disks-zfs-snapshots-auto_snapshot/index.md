<div class="dokuwiki export">

# Disks\|ZFS\|Snapshots\|Auto Snapshot

<div class="level1">

From this screen, you can set pools, datasets, volumes, or clones to have snapshots taken daily. Each autosnapshot task can have a different retention period, unless the autosnapshot is made recursive, and then the snapshots from the common parent have the same retention length. ![disks zfs snapshots auto snapshot](assets/documentation/setup_and_user_guide/disks_zfs_snapshots_auto_snapshot.png)

Click on the ![basic.add](assets/documentation/webgui_interface_and_setup/basic.add.png) icon to create a new snapshot.

Click on the ![basic.edit](assets/documentation/webgui_interface_and_setup/basic.edit.png) icon to manage an existing snapshot.

Click on the ![basic.delete](assets/documentation/webgui_interface_and_setup/basic.delete.png) icon to delete an existing snapshot.

</div>

## Disks\|ZFS\|Snapshots\|Auto Snapshot\|Add

<div class="level2">

On this screen, you choose your options. These include:

- <div class="li">

  Path (the pool, dataset, volume, or clone)

  </div>

- <div class="li">

  Name (cannot be modified)

  </div>

- <div class="li">

  Recursive (on or off)

  </div>

- <div class="li">

  Type (daily is the only option currently)

  </div>

- <div class="li">

  Schedule time (when you want the snapshot to occur daily)

  </div>

- <div class="li">

  Life Time (how long you want snapshots for that pool, dataset, volume, or clone to last)

  </div>

![disks zfs snapshots auto snapshot add](assets/documentation/setup_and_user_guide/disks_zfs_snapshots_auto_snapshot_add.png)

</div>

</div>
