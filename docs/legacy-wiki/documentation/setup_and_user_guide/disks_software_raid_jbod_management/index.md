<div class="dokuwiki export">

# Disks\|Software RAID\|JBOD\|Management

<div class="level1">

**“Just A Bunch Of Disks”**

JBOD is used to concatenate different disks of different sizes into one big volume, while a RAID0 use drives of the same size. JBODs don't provide any redundancy. **If one drive fails all data are lost**. The creation of a JBOD is quite simple. All you have to do is select the drives you want to use. See illustrations below.

</div>

## Disks\|Software RAID\|JBOD\|Add

<div class="level2">

- <div class="li">

  Setting a name for the JBOD

  </div>

- <div class="li">

  Selecting the drives for the JBOD. ( 160GB + 400GB + 250GB)

  </div>

![documentation setup and user guide disk software jbod add](assets/wiki/documentation_setup_and_user_guide_disk_software_jbod_add.png)

Create and Intialize …

And after pressing “Apply” we have an about 810GB JBOD which assumes as one big drive.

![documentation setup and user guide disk software jbod management](assets/wiki/documentation_setup_and_user_guide_disk_software_jbod_management.png)

Like any other RAID you can now Format and Mount.

For more information see:

<a href="https://www.freebsd.org/cgi/man.cgi?query=gconcat&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE&amp;arch=default&amp;format=html" class="urlextern" rel="ugc nofollow" title="https://www.freebsd.org/cgi/man.cgi?query=gconcat&amp;apropos=0&amp;sektion=0&amp;manpath=FreeBSD+11.2-RELEASE&amp;arch=default&amp;format=html">gconcat - disk concatenation control utility</a>

</div>

</div>
