<div class="dokuwiki export">

# Disks\|ZFS

<div class="level2">

Next to UFS ( Unix File System) XigmaNAS supports the ZFS (Zeta File System) by Sun Microsystems. In a nutshell you can say that ZFS isn't simply a filesystem, which also integrates Volume Management. This means ZFS also provides RAID functionality like RAID0/1/5 and various combinations.

<a href="https://en.wikipedia.org/wiki/ZFS" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/ZFS">ZFS</a>\

*\[…\]\
In computing, ZFS is a combined file system and logical volume manager designed by Sun Microsystems. The features of ZFS include support for high storage capacities, integration of the concepts of filesystem and volume management, snapshots and copy-on-write clones, continuous integrity checking and automatic repair, RAID-Z and native NFSv4 ACLs. ZFS is implemented as open-source software, licensed under the Common Development and Distribution License (CDDL). The ZFS name is a trademark of Sun.\
\[…\]*

A “Pool” is the basic unit of ZFS. Pools can have multiple components and multiple things created from them.

At minimum is one disk, creating a pool, creating a single filesystem. In this configuration, it acts like a partition, and not much more. (Even this is a simplistic view. Many benefits can exist without even being aware of them.)

Even with just a single-disk pool, the root filesystem can have additional filesystems (datasets, relatively limitless in quantity) crafted from its storage capacity. Additionally, each filesystem (dataset) can enable, disable, or inherit the behavior of its parent for a very comprehensive list of behavioral variables (compression, deduplication, atime, readonly, copies, mountpoint, to name a few).

</div>

# Usage

<div class="level2">

ZFS can be managed via WebUI and command line. To use one or more disks for ZFS following steps are needed:

- <div class="li">

  Add disk to your XigmaNAS server - [Disks management](../disks_management/index.md)

  </div>

- <div class="li">

  Format added disk(s) to ZFS - [Disks|Format](../disks_format/index.md)

  </div>

Now you can setup a ZFS. ZFS only uses two commands ( zfs and zpool). If you are familar with the commandline see the Links below. Any changes from the commandline can be imported to the WebUI.

</div>

# Links

<div class="level2">

For a better understanding, or if you like to get deeper into ZFS here are some links

- <div class="li">

  [ZFS guide](https://www.xigmanas.com/wiki/doku.php?id=zfs:main)

  </div>

- <div class="li">

  <a href="https://en.wikipedia.org/wiki/ZFS" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/ZFS">ZFS</a> - ZFS on Wikipedia

  </div>

- <div class="li">

  <a href="https://en.wikipedia.org/wiki/ZFS" class="urlextern" rel="ugc nofollow" title="https://en.wikipedia.org/wiki/ZFS">What is ZFS</a> - This article is about the Sun Microsystems filesystem

  </div>

- <div class="li">

  <a href="https://www.freebsd.org/cgi/man.cgi?query=zfs&amp;manpath=FreeBSD+11.2-RELEASE" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=zfs&amp;manpath=FreeBSD+11.2-RELEASE">man zfs</a> - FreeBSD ZFS Manualpage

  </div>

- <div class="li">

  <a href="https://www.freebsd.org/cgi/man.cgi?query=zpool&amp;manpath=FreeBSD+11.2-RELEASE" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=zpool&amp;manpath=FreeBSD+11.2-RELEASE">man zpool</a> - FreeBSD ZPOOL Manualpage

  </div>

</div>

</div>
