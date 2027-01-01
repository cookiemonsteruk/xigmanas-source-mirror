<div class="dokuwiki export">

# Disks\|ZFS\|Pools\|Virtual Device

<div class="level1">

On this page you can prepare disks you like to use in one of your Zpools.

![disks zfs pools virtual-device](assets/documentation/webgui_interface_and_setup/disks_zfs_pools_virtual-device.png)

Now click on the ![basic.add](assets/documentation/webgui_interface_and_setup/basic.add.png) icon to create a new Virtual Device and now you can setup a new vdev depending on the disks and choices you make here:

![disks zfs pools virtual-device add](assets/documentation/webgui_interface_and_setup/disks_zfs_pools_virtual-device_add.png)

Following Virtual device types are possible: Taken from the manpage: <a href="https://www.freebsd.org/cgi/man.cgi?query=zpool&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.0-RELEASE" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=zpool&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.0-RELEASE">zpool</a> - configures ZFS storage pools

<div class="table sectionedit2">

| Primary Type | Drive Quantity | Similar to | Description |
|----|----|----|----|
| STRIPE | One or more | Raid-0 | Drives act as pure storage, with no special safety/redundancy (similar to raid-0). With multiple similar-sized drives, this can increase performance, in that drives will be written to in parallel |
| MIRROR | Two or more | Raid-1 | Data is replicated in an identical fashion across all components of a mirror. A mirror with N disks of size X can hold X bytes and can withstand (N-1) devices failing before data integrity is compromised. |
| RAID-Z1 | Three or more | Raid-5 | Data and parity is striped across all disks within a raidz group. Addresses most of the weaknesses of Raid-5, allowing for better distribution of parity and elimination of the “RAID-5 write hole” (in which data and parity become inconsistent after a power loss). Listed in <span class="abbr" title="Graphical User Interface">GUI</span> as “Single Parity RAID-Z” |
| RAID-Z2 | 4 or more | Raid-6 | Adds more redundancy/safety built in, such that as many as 2 drives can fail before losing data. Listed in <span class="abbr" title="Graphical User Interface">GUI</span> as “Double Parity RAID-Z” |
| RAID-Z3 | 5 or more | 3disk redundancy | Yet more redundancy/safety. Up to 3 drives can fail before losing data. Listed in <span class="abbr" title="Graphical User Interface">GUI</span> as “Triple Parity RAID-Z” |
| RAIDZ | – | – | Synonym for Raidz1 |

</div>

<div class="table sectionedit3">

| Supporting Type | Description |
|----|----|
| HOT SPARE | A drive set aside and kept populated so that if any primary drive of a pool fails, the set-aside drive will be automatically used to replace the damaged/failed drive. |
| CACHE | One or more drives, usually SSD drives. Used to cache storage pool data. These devices provide an additional layer of caching between main memory and disk. For read-heavy workloads, where the working set size is much larger than what can be cached in main memory, using cache devices allow much more of this working set to be served from low-latency, low-seek-time media. Using cache devices provides the greatest performance improvement for random read-workloads of mostly static content, and filesystem metadata. |
| LOG | The ZFS Intent Log (ZIL) satisfies POSIX requirements for synchronous transactions. For instance, databases often require their transactions to be on stable storage devices when returning from a system call. NFS and other applications can also use fsync() to ensure data stability. By default, the intent log is allocated from blocks within the main pool. However, it might be possible to get better performance using separate intent log devices such as <a href="https://en.wikipedia.org/wiki/NVRAM" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/NVRAM">NVRAM</a> or a dedicated disk. |
| LOG (Mirror) | Multiple log devices can also be specified, and they can be mirrored. |

</div>

</div>

</div>
