2.4 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16 10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:------------------:|:--------:|
|         **Build/Install**         |
| autogen                       |  | OK | OK | OK |
| make                          |  | OK | OK | OK |
| make check                    |  | [#1031](https://github.com/kimchi-project/kimchi/issues/1031) |  [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | 
| make rpm / make deb           |  | OK | OK | OK |
| rpm / deb install             |  | OK  | OK | OK |
| rpm / deb uninstall           |  | OK  | OK | OK |
| autogen from dist tarball     |  | OK | OK | OK |
| make from dist tarball        |  | OK | OK | OK |
| make check from dist tarball  |  | [#1117](https://github.com/kimchi-project/kimchi/issues/1117) | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) |[#1116](https://github.com/kimchi-project/kimchi/issues/1116)|  
| make rpm / deb from dist tarball    |  | OK | OK | OK |
| service wokd start            |  | OK | OK | OK |  
| **Peers** |
| Discover Kimchi peers         |  |  |  |  |
| **Network Tab** | 
| View help page                  |  | OK | OK | OK |
| Create new isolated network     |  | OK | OK | OK |
| Create new NAT network          |  | OK | OK  | OK |
| Create new macvtap network      |  | OK |  | OK |
| Create new passthrough network  |  | OK |  | [#1118](https://github.com/kimchi-project/kimchi/issues/1118) |
| Create new VEPA network         |  | OK | OK | [#1118](https://github.com/kimchi-project/kimchi/issues/1118) |
| Create new bridged network      |  | OK | OK | [#1119](https://github.com/kimchi-project/kimchi/issues/1119) |
| Create new VLAN bridged network |  | OK | OK | [#1119](https://github.com/kimchi-project/kimchi/issues/1119) |
| Deactivate/Activate network    |  |  | OK |  |
| Edit network  |  | [#1033](https://github.com/kimchi-project/kimchi/issues/1033) [#1087](https://github.com/kimchi-project/kimchi/issues/1087) | OK  |  |
| Delete network  |  | OK | OK |  |
| Filter network view          |  | OK | OK |  |
| **Storage Tab** |
| View help page |  |  | OK |  | 
| Create DIR pool |  |  |  |  |
| Create NFS pool |  |  |  |  |
| Create logical pool |  |  |  |  |
| Create iSCSI pool   |  |  |  |  |
| Create SCSI FC pool |  |  |  |  |
| Extend a logical pool |  |  |  |  |
| Deactivate/Activate pool |  |  |  |  |
| Filter storage pool view |  |  |  |  |
| List storage volumes - List view |  |  |  |  |
| List storage volumes - Gallery view |  |  |  |  |
| Filter storage volumes in both view mode  |  |  |  |  |
| Delete pool |  |  |  |  |
| Add new volume  to DIR pool   |  |  |  |  |  
| Add new volume  to DIR pool   |  |  |  |  |  
| Add new volume  |  |  |  |  |
| Add new volume  |  |  |  |  |
| Add new volume  to logical  pool   |  |  |  |  |
| Add new volume  |  |  |  |  |
| Increase storage volume size |  |  |  |  |
| Reduce storage volume size   |  |  |  |  |
| Clone storage volume  |  |  |  |  |
| Wipe storage volume   |  |  |  |  |
| Delete storage volume |  |  |  |  |        
| Perform action in multiple storage volumes        |  |  |  |  |
| **Templates Tab** | 
| View help page  |  | OK | OK |  |
| View templates in List view  |  |  | OK |  |
| View templates in Gallery view   |  | OK |  |  |
| Filter templates in both view mode  |  | OK |  |  |
| Sort templates in both view mode  |  | OK |  |  |
| Create Template from local ISO    |  | OK | OK |  |
| Create Template from local img    |  |  | OK |  |
| Create Template from remote URL   |  | OK | OK |  |
| Create netboot Template           |  | OK | OK |  |
| Shallow scan choose file          |  | OK | OK |  |
| Shallow scan choose link          |  | OK | OK |  |
| Deep scan                         |  | OK |  |  |
| Filter ISO/IMG when creating Template |  | OK |  |  |
| Update template |  | OK | OK |  |
| Clone template  |  | OK | OK |  |
| Delete template |  | OK | OK |  |
| **Guests Tab** | 
| View help page  |  |  | OK |  |
| View guests in List view   |  |  | OK |  |
| View guests in Gallery view   |  |  | OK |  |
| Filter guests in both view mode   |  |  | OK |  |
| Create VM based on local ISO      |  |  | OK  |  |
| Create VM based on local IMG      |  |  |  |  |
| Create VM based on remote ISO     |  |  | OK |  |
| Create VM based on netboot Template    |  |  |  |  |
| Start VM |  |  | OK |  |
| Shutdown VM    |  |  | OK |  |
| Delete VM      |  |  | OK |  |
| Restart VM     |  |  | OK |  |
| Clone VM       |  |  | OK |  |
| Pause/Resume VM   |  |  | OK |  |
| Old/Live Migrate VM |  |  |  |  |
| Screenshot          |  |  |  |  |
| VNC / Spice / Serial Console   |  |  | OK |  |
| Processors utilization stats   |  |  | OK |  |
| Memory utilization stats       |  |  | OK |  |
| Storage IO stats               |  |  | OK |  |
| Disk IO stats                  |  |  | OK |  |
| Edit running VM  |  |  | OK |  |
| Edit powered off VM  |  |  | OK |  |