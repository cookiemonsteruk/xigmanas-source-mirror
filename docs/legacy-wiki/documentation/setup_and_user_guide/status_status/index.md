<div class="dokuwiki export">

# Monitoring

<div class="level2">

</div>

## Status \> System

<div class="level3">

This screen provides a general system overview, including:

- <div class="li">

  Hostname

  </div>

- <div class="li">

  Version and build information

  </div>

- <div class="li">

  Detected system and CPU

  </div>

- <div class="li">

  System uptime

  </div>

- <div class="li">

  Last configuration commit

  </div>

- <div class="li">

  CPU temperature(s), speed, and usage

  </div>

- <div class="li">

  Memory Usage

  </div>

- <div class="li">

  Load averages

  </div>

- <div class="li">

  Disk usage

  </div>

</div>

## Status \> Processes

<div class="level3">

This screen essentially contains the output of “top”, a system and process viewer with per-process memory and CPU usage information.

</div>

## Status \> Services

<div class="level3">

This screen displays running and configured services. A green check in “enabled” means the service should be running. Otherwise should not be running. A green check in “status” means the service is configured. Otherwise isn't configured. (“Status” results aren't particularly useful.)

</div>

## Status \> Interfaces

<div class="level3">

This screen displays information about your network adapters, including: (for each adapter)

- <div class="li">

  Name (driver)

  </div>

- <div class="li">

  MAC Address

  </div>

- <div class="li">

  Gateway

  </div>

- <div class="li">

  Media (10baseT, 100baseTX, etc)

  </div>

- <div class="li">

  MTU

  </div>

- <div class="li">

  I/O Packets (count and size)

  </div>

- <div class="li">

  I/O Errors and collisions (should be rare on modern networks)

  </div>

- <div class="li">

  Status

  </div>

</div>

## Status \> Disks

<div class="level3">

This screen displays information about your (configured) disks, including: (for each configured drive)

- <div class="li">

  Disk (device name)

  </div>

- <div class="li">

  Size

  </div>

- <div class="li">

  Description (either detected from drive or user-supplied)

  </div>

- <div class="li">

  Drive model and serial number (if detected)

  </div>

- <div class="li">

  Filesystem (as declared in Disks\|Management)

  </div>

- <div class="li">

  I/O Statistics

  </div>

- <div class="li">

  Temperature (if the drive supplies this information)

  </div>

- <div class="li">

  Status (online, faulted, etc.)

  </div>

</div>

## Status \> Monitoring

<div class="level3">

System Load:

This screens shows a running graph of traffic on the chosen network adapter for as far back as the last 120 seconds. The graph starts empty, but progressively fills with data. Once the graph is full (at 120 seconds), the graph will start to scroll and discard older data.

CPU Load:

This screen shows a CPU usage graph, very much similar to the traffic graph.

More Monitoring Graphs can be showed after enabled Monitoring in menu System \> Advanced \> Monitoring Setup

</div>

</div>
