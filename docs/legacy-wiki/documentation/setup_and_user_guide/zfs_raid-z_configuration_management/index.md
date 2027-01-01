<div class="dokuwiki export">

# ZFS

<div class="level1">

ZFS is an advanced file system designed to solve major problems found in previous storage subsystem software. Originally developed at Sun™, ongoing open source ZFS development has moved to the OpenZFS Project.

</div>

# What Makes

<div class="level1">

More than a file system, ZFS is fundamentally different from traditional file systems. Combining the traditionally separate roles of volume manager and file system provides ZFS with unique advantages. The file system is now aware of the underlying structure of the disks. Traditional file systems could exist on a single disk alone at a time. If there were two disks then creating two separate file systems was necessary. A traditional hardware RAID configuration avoided this problem by presenting the operating system with a single logical disk made up of the space provided by physical disks on top of which the operating system placed a file system. Even with software RAID solutions like those provided by GEOM, the UFS file system living on top of the RAID believes it’s dealing with a single device. ZFS' combination of the volume manager and the file system solves this and allows the creation of file systems that all share a pool of available storage. One big advantage of ZFS' awareness of the physical disk layout is that existing file systems grow automatically when adding extra disks to the pool. This new space then becomes available to the file systems. ZFS can also apply different properties to each file system. This makes it useful to create separate file systems and datasets instead of a single monolithic file system.

ZFS RAIDZ Drive Requirements:

- <div class="li">

  RAID Z requires 3 drives or more

  </div>

- <div class="li">

  RAID Z2 requires 5 drives or more

  </div>

- <div class="li">

  RAID Z3 requires 8 drives or more

  </div>

</div>

</div>
