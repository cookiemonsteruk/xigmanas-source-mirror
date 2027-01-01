<div class="dokuwiki export">

# Disks\|Software RAID\|RAID1\|Information

<div class="level1">

<div class="table sectionedit2">

<table class="inline">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="row0">
<th class="col0">Healthy</th>
<th class="col1">Degraded</th>
</tr>
</thead>
<tbody>
<tr class="row1">
<td class="col0">Geom name: RAID1<br />
State: COMPLETE<br />
Components: 2<br />
Balance: round-robin<br />
Slice: 4096<br />
Flags: NONE<br />
GenID: 0<br />
SyncID: 1<br />
ID: 2358363486<br />
Providers:<br />
1. Name: mirror/RAID1<br />
   Mediasize: 171798691328 (160G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
Consumers:<br />
1. Name: da0<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r1w1e1<br />
   State: ACTIVE<br />
   Priority: 0<br />
   Flags: NONE<br />
   GenID: 0<br />
   SyncID: 1<br />
   ID: 4091393736<br />
2. Name: da1<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r1w1e1<br />
   State: ACTIVE<br />
   Priority: 1<br />
   Flags: NONE<br />
   GenID: 0<br />
   SyncID: 1<br />
   ID: 2352489080<br />
<br />
<br />
<br />
</td>
<td class="col1">Geom name: RAID1<br />
State: DEGRADED<br />
Components: 2<br />
Balance: round-robin<br />
Slice: 4096<br />
Flags: NONE<br />
GenID: 0<br />
SyncID: 1<br />
ID: 2358363486<br />
Providers:<br />
1. Name: mirror/RAID1<br />
   Mediasize: 171798691328 (160G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
Consumers:<br />
1. Name: da0<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r1w1e1<br />
   State: ACTIVE<br />
   Priority: 0<br />
   Flags: NONE<br />
   GenID: 0<br />
   SyncID: 1<br />
   ID: 4091393736<br />
  <br />
 </td>
</tr>
</tbody>
</table>

</div>

This shows the current state of RAID1. The examples above show a “Healthy” and a “Degraded” RAID1.

<div class="plugin_note noteclassic">

Note - The information displayed in this Tab automatically updates every 5 seconds.

</div>

</div>

</div>
