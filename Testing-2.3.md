<style>
    blocker {
    background-color: rgb    ;
}
    minor {
    background-color: rgb    ;
}
    pass {
    background-color: rgb    ;
}
</style>

2.3 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | RHEL 7.2 | Fedora 24 | Ubuntu 16.04 | openSUSE 42.1 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:-----:|
|         **Build/Install**         |
| autogen                       |      |      | OK | OK | OK |
| make                          |      |      | OK | OK | OK |
| make check                    |      |      |    | [#1003](https://github.com/kimchi-project/kimchi/issues/1003) | [#1002](https://github.com/kimchi-project/kimchi/issues/1002) |
| make rpm / make deb           |      |      | OK | OK | OK |
| rpm / deb install             |      |      | OK | OK | OK |
| rpm / deb uninstall           |      |      | OK | OK | OK |
| autogen from dist tarball     |      |      |    | OK | OK |
| make from dist tarball        |      |      |    | OK | OK |
| make check from dist tarball  |      |      |    | [#1004](https://github.com/kimchi-project/kimchi/issues/1004) | [#1002](https://github.com/kimchi-project/kimchi/issues/1002) |
| make rpm from dist tarball    |      |      |    | OK | OK |
| service wokd start            |      |      | OK | OK | OK |
|       **Peers**         |
| Discover Kimchi peers         |      |      |              |           |    |
|       **Network Tab**       |
| View help page                  |      |      | OK | OK | OK |
| Create new isolated network     |      |      | OK | OK | OK |
| Create new NAT network          |      |      | OK | OK | OK |
| Create new macvtap network      |      |      | OK | OK | OK |
| Create new passthrough network  |      |      | N/A | OK | OK |
| Create new VEPA network         |      |      | N/A | OK | OK |
| Create new bridged network      |      |      | N/A | OK | [#650](https://github.com/kimchi-project/kimchi/issues/650) [#858](https://github.com/kimchi-project/kimchi/issues/858) |
| Create new VLAN bridged network     |      |      | N/A | OK | [#650](https://github.com/kimchi-project/kimchi/issues/650) [#858](https://github.com/kimchi-project/kimchi/issues/858) |
| Deactivate/Activate network (for each network type)   |      |      | OK | OK | OK |
| Edit network (for each network type)                  |      |      | OK | OK | [#1006](https://github.com/kimchi-project/kimchi/issues/1006) [#1008](https://github.com/kimchi-project/kimchi/issues/1008) |
| Delete network (for each network type)                |      |      | OK | OK | OK |
| Filter network view             |      |      | OK | OK | OK |
|       **Storage Tab**      |
| View help page     |      |      |              |           |    |
| Create DIR pool         |            |            |            |            | OK |
| Create NFS pool         |            |            |            |            |    |
| Create logical pool     |            |            |            |            | OK |
| Create iSCSI pool       |            |            |            |            |    |
| Create SCSI FC pool     |            |            |            |            |    |
| Extend a logical pool                         |            |            |            |            |    |
| Deactivate/Activate pool (for each pool type) |            |            |            |            | [#1009](https://github.com/kimchi-project/kimchi/issues/1009) |
| Filter storage pool view      |            |            |            |            |    |
| List storage volumes - List view (for each pool type)       |            |            |      |            |    |
| List storage volumes - Gallery view (for each pool type)       |            |       |       |            |    |
| Filter storage volumes in both view mode     |            |            |            |            |    |
| Delete pool (for each pool type)                 |            |            |            |            |    |
| Add new volume (remote URL) to DIR pool       |            |            |            |            |    |
| Add new volume (upload file) to DIR pool       |            |            |            |            |    |
| Add new volume (remote URL) to NFS pool       |            |            |            |            |    |
| Add new volume (upload file) to NFS pool       |            |            |            |            |    |
| Add new volume (remote URL) to logical  pool       |            |            |            |            |    |
| Add new volume (upload file) to logical pool       |            |            |            |            |    |
| Increase storage volume size (for each pool type)       |            |            |            |            |    |
| Reduce storage volume size (for each pool type)       |            |            |            |            |    |
| Clone storage volume (for each pool type)       |            |            |            |            |    |
| Wipe storage volume (for each pool type)       |            |            |            |            |    |
| Delete storage volume (for each pool type)       |            |            |            |            |    |
| Perform action in multiple storage volumes       |            |            |            |               | |
|       **Templates Tab**        |
| View help page     |      |      |              |           |    |
| View templates in List view   |            |      |              |           |    |
| View templates in Gallery view   |            |      |              |           |    |
| Filter templates in both view mode   |            |      |              |           |    |
| Sort templates in both view mode   |            |      |              |           |    |
| Create Template from local ISO   |            |      |              |           |    |
| Create Template from local img   |            |      |              |           |    |
| Create Template from remote URL  | (disabled) |      |              |           |    |
| Create netboot Template |  |      |              |           |    |
| Shallow scan choose file      |            |      |              |           |    |
| Shallow scan choose link      |            |      |              |           |    |
| Deep scan                     |            |      |              |           |    |
| Filter ISO/IMG when creating Template|            |      |              |           |    |
| Update template (all fields)  |            |      |              |           |    |
| Clone template                |            |      |              |           |    |
| Delete template               |            |      |              |           |    |
|       **Guests Tab**       |
| View help page     |      |      |              |           |    |
| View guests in List view   |            |      |              |           |    |
| View guests in Gallery view   |            |      |              |           |    |
| Filter guests in both view mode   |            |      |              |           |    |
| Sort guests in both view mode   |            |      |              |           |    |
| Create VM based on local ISO       |      |      |              |           |    |
| Create VM based on local IMG       |      |      |              |           |    |
| Create VM based on remote ISO      | ---- |      |              |           |    |
| Create VM based on netboot Template|      |      |              |           |    |
| Start VM (for each template type)  |      |      |              |           |    |
| Stop VM                            |      |      |              |           |    |
| Delete VM                          |      |      |              |           |    |
| Restart VM                         |      |      |              |           |    |
| Clone VM (for each template type)  |      |      |              |           |    |
| Pause/Resume VM                    |      |      |              |           |    |
| Old/Live Migrate VM (for each template type)|      |      |              |           |    |
| Screenshot (Gallery view)          |      |      |              |           |    |
| VNC / Spice / Serial Console       |      |      |              |           |    |
| Processors utilization stats       |      |      |              |           |    |
| Memory utilization stats           |      |      |              |           |    |
| Storage IO stats                   |      |      |              |           |    |
| Disk IO stats                      |      |      |              |           |    |
| Edit running VM (all fields)       |      |      |              |           |    |
| Edit powered off VM (all fields)   |      |      |              |           |    |