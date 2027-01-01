<div class="dokuwiki export">

# Disks\|Software RAID\|RAID0\|Information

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
<td class="col0">Geom name: myRAID0<br />
State: UP<br />
Status: Total=2, Online=2<br />
Type: AUTOMATIC<br />
Stripesize: 65536<br />
ID: 164881522<br />
Providers:<br />
1. Name: stripe/myRAID0<br />
   Mediasize: 343597252608 (320G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
Consumers:<br />
1. Name: da2<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Number: 0<br />
2. Name: da3<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Number: 1</td>
<td class="col1">Geom name: myRAID0<br />
State: DOWN<br />
Status: Total=2, Online=1<br />
Type: AUTOMATIC<br />
Stripesize: 65536<br />
ID: 164881522<br />
Consumers:<br />
1. Name: da3<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Number: 1<br />
 </td>
</tr>
</tbody>
</table>

</div>

This shows the current state of RAID0. The examples above show a “Healthy” and a “Degraded” RAID1.

<div class="plugin_note noteclassic">

Note - The information displayed in this Tab automatically updates every 5 seconds.

</div>

</div>

</div>
