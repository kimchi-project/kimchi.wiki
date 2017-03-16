2.4 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16 10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:------------------:|:--------:|
|         **Build/Install**         |
| autogen                       |  |  | OK | OK |
| make                          |  |  | OK | OK |
| make check                    |  |  |  [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | 
| make rpm / make deb           |  |  | OK | OK |
| rpm / deb install             |  |  | OK | OK |
| rpm / deb uninstall           |  |  | OK | OK |
| autogen from dist tarball     |  |  | OK | OK |
| make from dist tarball        |  |  | OK | OK |
| make check from dist tarball  |  |  | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) |[#1116](https://github.com/kimchi-project/kimchi/issues/1116)|  
| make rpm from dist tarball    |  |  | OK | OK |
| service wokd start            |  |  | OK | OK |  
| **Peers** |
| Discover Kimchi peers         |  |  |  |  |
| **Network Tab** | 
| View help page                  |  |  | OK |  |
| Create new isolated network     |  |  | OK |  |
| Create new NAT network          |  |  | OK  |  |
| Create new macvtap network      |  |  |  |  |
| Create new passthrough network  |  |  |  |  |
| Create new VEPA network         |  |  | OK |  |
| Create new bridged network      |  |  | OK |  |
| Create new VLAN bridged network |  |  | OK |  |
| Deactivate/Activate network    |  |  | OK |  |
| Edit network  |  |  | OK  |  |
| Delete network  |  |  | OK |  |
| Filter network view          |  |  | OK |  |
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
| View help page  |  |  | OK |  |
| View templates in List view  |  |  |  |  |
| View templates in Gallery view   |  |  |  |  |
| Filter templates in both view mode  |  |  |  |  |
| Sort templates in both view mode  |  |  |  |  |
| Create Template from local ISO    |  |  |  |  |
| Create Template from local img    |  |  |  |  |
| Create Template from remote URL   |  |  |  |  |
| Create netboot Template           |  |  |  |  |
| Shallow scan choose file          |  |  |  |  |
| Shallow scan choose link          |  |  |  |  |
| Deep scan                         |  |  |  |  |
| Filter ISO/IMG when creating Template |  |  |  |  |
| Update template |  |  |  |  |
| Clone template  |  |  |  |  |
| Delete template |  |  |  |  |
| Guests Tab | 
| View help page  |  |  |  |  |
| View guests in List view   |  |  |  |  |
| View guests in Gallery view   |  |  |  |  |
| Filter guests in both view mode   |  |  |  |  |
| Create VM based on local ISO      |  |  |  |  |
| Create VM based on local IMG      |  |  |  |  |
| Create VM based on remote ISO     |  |  |  |  |
| Create VM based on netboot Template    |  |  |  |  |
| Start VM |  |  |  |  |
| Shutdown VM    |  |  |  |  |
| Delete VM      |  |  |  |  |
| Restart VM     |  |  |  |  |
| Clone VM       |  |  |  |  |
| Pause/Resume VM   |  |  |  |  |
| Old/Live Migrate VM |  |  |  |  |
| Screenshot          |  |  |  |  |
| VNC / Spice / Serial Console   |  |  |  |  |
| Processors utilization stats   |  |  |  |  |
| Memory utilization stats       |  |  |  |  |
| Storage IO stats               |  |  |  |  |
| Disk IO stats                  |  |  |  |  |
| Edit running VM  |  |  |  |  |
| Edit powered off VM  |  |  |  |  |