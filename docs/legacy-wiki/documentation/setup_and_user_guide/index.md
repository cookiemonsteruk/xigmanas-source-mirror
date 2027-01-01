<div class="dokuwiki export">

# XigmaNAS Setup and User Guide

<div class="level1">

***Still a work in progress* \[Important\]**

The goal of this manual is to provide a starting point for you to install and use XigmaNAS. Sections 1 and 2 of this manual cover basic installation of XigmaNAS and include processes and procedures that may help you configure and use some of the services included in XigmaNAS. If you need to know *how to do something*, you may find it in these first 2 sections of the manual.

Sections 3 and beyond cover details and more advanced features of XigmaNAS. In these sections, you can find brief explanations about the options and settings you see in the WebGUI. If you need to know *what something is or does*, you will probably find it in Section 3 or beyond.

XigmaNAS is easy to install, configure and manage. It is arguably the simplest and most full-featured NAS <span class="abbr" title="Operating System">OS</span> available. However, XigmaNAS is not a [turnkey system](../../faq/0128/index.md), you are the <a href="https://en.wikipedia.org/wiki/Oem" class="interwiki iw_wp" title="https://en.wikipedia.org/wiki/Oem">OEM</a>, it is up to you to already know or learn about the services and features provided by XigmaNAS so you can make effective use of your server.

<div class="plugin_note notewarning">

**While trying to be as helpful as possible, this manual WILL NOT TRY TO**:

- <div class="li">

  Teach you what RAID is, how to set-up a network or manage a firewall.

  </div>

- <div class="li">

  Teach you system administration and how to manage Users and Groups.

  </div>

- <div class="li">

  Help you select the best MotherBoard or hard drive controller, etc..

  </div>

- <div class="li">

  Show you how to do many other things like how to configure iSCSI to work with your ESXi server in an AD Domain.

  </div>

You will need to know things like this already or learn about them from other resources.

</div>

------------------------------------------------------------------------

</div>

## 1 - Introduction

<div class="level2">

1.  <div class="li">

    [Hardware Requirements](hardware_requirements/index.md)

    </div>

2.  <div class="li">

    [Limitations](limitations/index.md)

    </div>

3.  <div class="li">

    [Getting Help](getting_help/index.md)

    </div>

</div>

## 2 - Install

<div class="level2">

1.  <div class="li">

    [Installation and Configuration Overview](installation_and_configuration_overview/index.md)

    </div>

2.  <div class="li">

    [Using XigmaNAS with the CDROM and a removable disk (LiveCD mode)](using_xigmanas_with_the_cdrom_and_a_removable_disk_livecd_mode/index.md)

    </div>

3.  <div class="li">

    [Embedded install with installer image on a USB stick](embedded_install_with_installer_image_on_a_usb_stick/index.md)

    </div>

4.  <div class="li">

    [Installing XigmaNAS on disk](installing_xigmanas_on_disk/index.md)

    </div>

</div>

## 3 - Initial configuration

<div class="level2">

1.  <div class="li">

    [LAN interface and IP configuration](lan_interface_and_ip_configuration/index.md)

    </div>

2.  <div class="li">

    [Basic Configuration](basic_configuration/index.md)

    </div>

3.  <div class="li">

    [Network Configuration](network_configuration/index.md)

    </div>

4.  <div class="li">

    [Software RAID Configuration & Management](software_raid_configuration_management/index.md)

    </div>

5.  <div class="li">

    [ZFS RAID-Z Configuration & Management](zfs_raid-z_configuration_management/index.md)

    </div>

</div>

## 4 - Access Control

<div class="level2">

1.  <div class="li">

    [Users & Groups](users_groups/index.md)

    </div>

</div>

## 5 - Status

<div class="level2">

1.  <div class="li">

    [Monitoring](status_status/index.md)

    </div>

2.  <div class="li">

    [Diagnostics & Logs](diagnostics_logs/index.md)

    </div>

</div>

## 6 - Tools

<div class="level2">

1.  <div class="li">

    [Tools](tools/index.md)

    </div>

2.  <div class="li">

    [Getting Help](help/index.md)

    </div>

3.  <div class="li">

    [Upgrading XigmaNAS](upgrading_xigmanas/index.md)

    </div>

</div>

## 7 - WebGUI

<div class="level2">

1.  <div class="li">

    [WebGUI Interface and Setup](webgui_interface/index.md)

    </div>

</div>

</div>

```{toctree}
:maxdepth: 2

access_active_directory/index
access_groups/index
afp/index
basic_client_configuration/index
basic_configuration/index
basic_configuration_connection/index
diagnostics_arp_tables/index
diagnostics_information/index
diagnostics_log/index
diagnostics_logs/index
diagnostics_ping/index
diagnostics_routing_tables/index
diagnostics_traceroute/index
disk_encryption/index
disk_encryption_tools/index
disks-zfs-snapshots-auto_snapshot/index
disks-zfs-snapshots-clone/index
disks-zfs-snapshots-information/index
disks-zfs-snapshots-snapshot/index
disks-zfs-volumes-information/index
disks-zfs-volumes-volume/index
disks_format/index
disks_management/index
disks_mount_point_fsck/index
disks_mount_point_tools/index
disks_software_raid_jbod_information/index
disks_software_raid_jbod_management/index
disks_software_raid_jbod_tools/index
disks_software_raid_raid0_1_5_information/index
disks_software_raid_raid0_1_5_management/index
disks_software_raid_raid0_1_5_tools/index
disks_software_raid_raid0_information/index
disks_software_raid_raid0_management/index
disks_software_raid_raid0_tools/index
disks_software_raid_raid1_information/index
disks_software_raid_raid1_tools/index
disks_software_raid_raid5_management/index
disks_software_raid_raid5_tools/index
disks_zfs_configuration_current/index
disks_zfs_configuration_detected/index
disks_zfs_configuration_synchronize/index
disks_zfs_datasets_dataset/index
disks_zfs_datasets_information/index
disks_zfs_pools_information/index
disks_zfs_pools_management/index
disks_zfs_pools_tools/index
disks_zfs_pools_virtual_device/index
embedded_install_with_installer_image_on_a_usb_stick/index
ftp-file_transfer_protocol/index
general_system_options/index
getting_help/index
hardware_requirements/index
hdd_format/index
help/index
installation_and_configuration_overview/index
installing_xigmanas_on_disk/index
iscsi_initiator/index
lan_interface_and_ip_configuration/index
limitations/index
link_aggregation_and_failover/index
logout/index
mount_point_management/index
network_configuration/index
network_firewall/index
network_hosts/index
network_interface_lan/index
network_interface_management/index
network_proxy/index
network_static_routes/index
nfs/index
nfs_clients/index
password-less_key_authentication/index
rsync/index
secure_ftpes_configuration/index
secure_sftp_configuration/index
services_bittorrent/index
services_cifs_smb_samba/index
services_cifs_smb_shares/index
services_dynamic_dns/index
services_ftp_modules/index
services_lcdproc/index
services_nfs_shares/index
services_rsync_client/index
services_rsync_server/index
services_rsync_server_modules/index
services_rsync_server_settings/index
services_snmp/index
services_ssh/index
services_tftp/index
services_ups/index
services_webserver/index
smart/index
software_raid/index
software_raid_configuration_management/index
software_raid_raid1_management/index
status_disks/index
status_interfaces/index
status_monitoring_monitoring/index
status_processes/index
status_services/index
status_status/index
status_system/index
system_advanced/index
system_advanced_command_scripts/index
system_advanced_cron/index
system_advanced_email/index
system_advanced_email_reports/index
system_advanced_monitoring/index
system_advanced_swap/index
system_backup_restore/index
system_factory_defaults/index
system_firmware_upgrade/index
system_general_password/index
system_reboot_now/index
system_reboot_scheduled/index
system_shutdown_now/index
system_shutdown_scheduled/index
testing_connecting/index
tools/index
tools_command/index
tools_file_editor/index
unison/index
upgrading_xigmanas/index
upnp_dlna-fuppes/index
upnp_dlna-minidlna/index
user_management/index
users_groups/index
using_services/index
using_xigmanas_with_the_cdrom_and_a_removable_disk_livecd_mode/index
virtualization_virtualbox/index
vlan/index
webgui_interface/index
zfs/index
zfs_raid-z_configuration_management/index
```
