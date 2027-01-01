<div class="dokuwiki export">

# Disks\|ZFS\|Volumes\|Volume

<div class="level1">

<div class="plugin_note noteimportant">

Average users WILL NOT use volumes. If you're looking to create additional filesystems from a ZFS pool, what you're really looking for is [Datasets](../disks_zfs_datasets_dataset/index.md).

</div>

**Volume:**

In additional to regular file system datasets, ZFS can also create volumes, which are block devices. Volumes have many of the same features, including copy-on-write, snapshots, clones, and checksumming. Volumes can be useful for running other file system formats on top of ZFS, such as UFS virtualization, or exporting iSCSI extents.

**Deduplication:** Checksums make it possible to detect duplicate blocks of data as they are written. With deduplication, the reference count of an existing, identical block is increased, saving storage space. To detect duplicate blocks, a deduplication table (DDT) is kept in memory. The table contains a list of unique checksums, the location of those blocks, and a reference count. When new data is written, the checksum is calculated and compared to the list. If a match is found, the existing block is used. The SHA256 checksum algorithm is used with deduplication to provide a secure cryptographic hash. Deduplication is tunable. If dedup is on, then a matching checksum is assumed to mean that the data is identical. If dedup is set to verify, then the data in the two blocks will be checked byte-for-byte to ensure it is actually identical. If the data is not identical, the hash collision will be noted and the two blocks will be stored separately.

Because DDT must store the hash of each unique block, it consumes a very large amount of memory. A general rule of thumb is 5-6 <span class="abbr" title="Gigabyte">GB</span> of ram per 1 TB of deduplicated data). In situations where it is not practical to have enough RAM to keep the entire DDT in memory, performance will suffer greatly as the DDT must be read from disk before each new block is written. Deduplication can use L2ARC to store the DDT, providing a middle ground between fast system memory and slower disks. Consider using compression instead, which often provides nearly as much space savings without the additional memory requirement.

When you created volumes, those will be listed here in the overview: ![disks zfs volumes volumes](assets/documentation/webgui_interface_and_setup/disks_zfs_volumes_volumes.png)

Click on the ![basic.add](assets/documentation/webgui_interface_and_setup/basic.add.png) icon to create a new volume.

![disks zfs volumes volumes add](assets/documentation/webgui_interface_and_setup/disks_zfs_volumes_volumes_add.png)

</div>

</div>
