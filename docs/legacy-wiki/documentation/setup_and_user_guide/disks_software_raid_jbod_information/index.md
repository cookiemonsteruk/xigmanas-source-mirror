<div class="dokuwiki export">

# Disks\|Software RAID\|JBOD\|Information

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
<td class="col0">Geom name: myJBOD<br />
State: UP<br />
Status: Total=3, Online=3<br />
Type: AUTOMATIC<br />
ID: 71488985<br />
Providers:<br />
1. Name: concat/myJBOD<br />
   Mediasize: 869730875904 (810G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
Consumers:<br />
1. Name: da4<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Start: 0<br />
   End: 171798691328<br />
2. Name: da5<br />
   Mediasize: 268435456000 (250G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Start: 171798691328<br />
   End: 440234146816<br />
3. Name: da6<br />
   Mediasize: 429496729600 (400G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Start: 440234146816<br />
   End: 869730875904</td>
<td class="col1">Geom name: myJBOD<br />
State: DOWN<br />
Status: Total=3, Online=2<br />
Type: AUTOMATIC<br />
ID: 71488985<br />
Consumers:<br />
1. Name: da4<br />
   Mediasize: 171798691840 (160G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Start: 0<br />
   End: 171798691328<br />
2. Name: da6<br />
   Mediasize: 429496729600 (400G)<br />
   Sectorsize: 512<br />
   Mode: r0w0e0<br />
   Start: 440234146816<br />
   End: 869730875904<br />
 </td>
</tr>
</tbody>
</table>

</div>

This shows the current state of JBOD. The examples above show a “Healthy” and a “Degraded” JBOD.

<div class="plugin_note noteclassic">

Note - The information displayed in this Tab automatically updates every 5 seconds.

</div>

</div>

</div>
