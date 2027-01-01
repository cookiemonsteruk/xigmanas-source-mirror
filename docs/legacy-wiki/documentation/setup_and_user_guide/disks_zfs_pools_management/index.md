<div class="dokuwiki export">

# Disks\|ZFS\|Pools\|Management

<div class="level1">

![disks zfs pools management](assets/documentation/webgui_interface_and_setup/disks_zfs_pools_management.png)

<div class="table sectionedit2">

|  |  |
|----|----|
| Name | The name of the pool. |
| Size | The total size of the pool, equal to the sum of the sizes of all top-level virtual devices. |
| Alloc | The amount of physical space allocated to all datasets and internal metadata. Note that this amount differs from the amount of disk space as reported at the file system level. |
| Free | The amount of unallocated space in the pool. |
| Frag | The amount of fragmentation in the pool. |
| Capacity | The amount of disk space used, expressed as a percentage of the total disk space. |
| Health | The current health status of the pool. |
| Altroot | The alternate root of the pool, if one exists. |

</div>

To create a Zpool you have to enter a Name and select the Virtual Devices you like to use.

“*Root*” and “*Mount point*” are optional.

<div class="table sectionedit3">

|  |  |
|----|----|
| Root | Unless this option is specified the name of the Zpool is the same you entered under “Name”. On the screenshot you can see the Zpool is called “tank”, here you can change the name to a diffrent one. |
| Mount point | Here you can change the mount point of your Zpool. Default is /mnt/\<Name\> or /mnt/\<Root\> if you change to “Root”. |

</div>

</div>

## Disks\|ZFS\|Pools\|Management\|Add

<div class="level2">

On this page you can create Zpool's out of your [Virtual Devices](../disks_zfs_pools_virtual_device/index.md). (these must have been configured already)

The screenshot's below show a RAIDZ + Hot Spare. Because FreeBSD's ZFS implementation still does not actually use Hot Spares yet, if one of the drives fails it will NOT be automatically replaced by the Hot Spare. Hot Spare(s) can be assigned to multiple pools, and would be snagged by the pool that needs it first, if FreeBSD's ZFS implementation did so. This is actually serendipity as far as data safety is concerned <a href="http://blog.open-e.com/why-a-hot-spare-hard-disk-is-a-bad-idea/" class="urlextern" rel="ugc nofollow" title="http://blog.open-e.com/why-a-hot-spare-hard-disk-is-a-bad-idea/">according to some qualified sources</a>.

We also see here that in this case I did forget to setup a virtual device first! ![disks zfs pools management add](assets/documentation/webgui_interface_and_setup/disks_zfs_pools_management_add.png)

</div>

## Links:

<div class="level2">

<a href="http://www.freebsd.org/cgi/man.cgi?query=zpool&amp;manpath=FreeBSD+9.0-RELEASE" class="urlextern" rel="ugc nofollow" title="http://www.freebsd.org/cgi/man.cgi?query=zpool&amp;manpath=FreeBSD+9.0-RELEASE">zpool</a> - FreeBSD zpool manualpage - Used to create/configure ZFS storage pools

<a href="http://blog.open-e.com/why-a-hot-spare-hard-disk-is-a-bad-idea/" class="urlextern" rel="ugc nofollow" title="http://blog.open-e.com/why-a-hot-spare-hard-disk-is-a-bad-idea/">Why a HOT-SPARE Hard Disk is a bad idea?</a> from <a href="http://blog.open-e.com" class="urlextern" rel="ugc nofollow" title="http://blog.open-e.com">http://blog.open-e.com</a>

</div>

</div>
