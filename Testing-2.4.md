2.4 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | Fedora 25 | Ubuntu 16 10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:---------:|:------------:|:------------------:|:--------:|
|         **Build/Install**         |
| autogen                       | OK | OK | OK | OK |
| make                          | OK | OK | OK | OK |
| make check                    | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | [#1031](https://github.com/kimchi-project/kimchi/issues/1031) |  [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | 
| make rpm / make deb           | OK | OK | OK | OK |
| rpm / deb install             | OK | OK  | OK | OK |
| rpm / deb uninstall           | OK | OK  | OK | OK |
| autogen from dist tarball     | OK | OK | OK | OK |
| make from dist tarball        | OK | OK | OK | OK |
| make check from dist tarball  | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) | [#1117](https://github.com/kimchi-project/kimchi/issues/1117) | [#1116](https://github.com/kimchi-project/kimchi/issues/1116) |[#1116](https://github.com/kimchi-project/kimchi/issues/1116)|  
| make rpm / deb from dist tarball    | OK | OK | OK | OK |
| service wokd start            | OK | OK | OK | OK |  
| **Peers** |
| Discover Kimchi peers         |  | [#1123](https://github.com/kimchi-project/kimchi/issues/1123) | [#1123](https://github.com/kimchi-project/kimchi/issues/1123) |  |
| **Network Tab** | 
| View help page                  | OK | OK | OK | OK |
| Create new isolated network     | OK | OK | OK | OK |
| Create new NAT network          | OK | OK | OK  | OK |
| Create new macvtap network      | OK | OK | OK  | OK |
| Create new passthrough network  | OK | OK | [#1118](https://github.com/kimchi-project/kimchi/issues/1118) | [#1118](https://github.com/kimchi-project/kimchi/issues/1118) |
| Create new VEPA network         | OK | OK | OK | [#1118](https://github.com/kimchi-project/kimchi/issues/1118) |
| Create new bridged network      | OK | OK | OK | [#1119](https://github.com/kimchi-project/kimchi/issues/1119) |
| Create new VLAN bridged network | OK | OK | OK | [#1119](https://github.com/kimchi-project/kimchi/issues/1119) |
| Deactivate/Activate network    | OK | OK | OK | OK |
| Edit network  | OK | [#1033](https://github.com/kimchi-project/kimchi/issues/1033) [#1087](https://github.com/kimchi-project/kimchi/issues/1087) | OK  | OK |
| Delete network  |  | OK | OK | OK |
| Filter network view          |  | OK | OK | OK |
| **Storage Tab** |
| View help page | OK | OK | OK | OK | 
| Create DIR pool | OK | OK | OK | OK |
| Create NFS pool | OK | OK | OK | OK |
| Create logical pool | OK | OK | OK  | OK |
| Create iSCSI pool   | OK | N/A | OK | OK |
| Create SCSI FC pool | OK | N/A | OK | OK |
| Extend a logical pool | OK | OK | OK | OK |
| Deactivate/Activate pool | OK | OK | OK | OK |
| Filter storage pool view | OK | OK | OK | OK |
| List storage volumes - List view | OK | OK | OK  | OK |
| List storage volumes - Gallery view | OK | OK | OK | OK |
| Filter storage volumes in both view mode  | OK | OK | OK | OK |
| Delete pool | OK | OK | OK  | OK |
| Add new volume  to DIR pool (upload)  | OK | OK | OK | OK |  
| Add new volume  to DIR pool (download)  | OK | OK | OK | OK |  
| Add new volume (upload)  | OK | OK | OK | OK |
| Add new volume (download) | OK | OK | OK | OK |
| Add new volume to logical pool (upload) | OK | OK | OK | OK |
| Add new volume to logical pool (download) | OK | OK | OK | OK |
| Increase storage volume size | OK | OK | OK | OK |
| Reduce storage volume size   | OK | OK | OK | OK |
| Clone storage volume  | OK | [#1121](https://github.com/kimchi-project/kimchi/issues/1121) | [#1121](https://github.com/kimchi-project/kimchi/issues/1121) | OK |
| Wipe storage volume   | OK | OK | OK | OK |
| Delete storage volume | OK | [#1122](https://github.com/kimchi-project/kimchi/issues/1122) | OK | OK |        
| Perform action in multiple storage volumes        | OK | OK | OK  | OK |
| **Templates Tab** | 
| View help page  | OK | OK | OK | OK |
| View templates in List view  | OK | OK | OK | OK |
| View templates in Gallery view   | OK | OK | OK | OK |
| Filter templates in both view mode  | OK | OK | OK  | OK |
| Sort templates in both view mode  | OK | OK | OK | OK |
| Create Template from local ISO    | OK | OK | OK | OK |
| Create Template from local img    | OK | OK | OK | OK |
| Create Template from remote URL   | OK | OK | OK | OK |
| Create netboot Template           | OK | OK | OK | OK |
| Shallow scan choose file          | OK | OK | OK | OK |
| Shallow scan choose link          | OK | OK | OK | OK |
| Deep scan                         | OK | OK | OK | OK |
| Filter ISO/IMG when creating Template | OK | OK | OK | OK |
| Update template | OK | OK | OK | OK |
| Clone template  | OK | OK | OK | OK |
| Delete template | OK | OK | OK | OK |
| **Guests Tab** | 
| View help page  | OK | OK | OK | OK |
| View guests in List view   | OK | OK | OK | OK |
| View guests in Gallery view   | OK | OK | OK | OK |
| Filter guests in both view mode   | OK | OK | OK | OK |
| Create VM based on local ISO      | OK | OK | OK  | OK |
| Create VM based on local IMG      | OK | OK | OK | OK |
| Create VM based on remote ISO     | OK | OK | OK | OK |
| Create VM based on netboot Template    | OK | OK | OK | OK |
| Start VM | OK | OK | OK | OK |
| Shutdown VM    | OK | OK | OK | OK |
| Delete VM      | OK | OK | OK | OK |
| Restart VM     | OK | OK | OK | OK |
| Clone VM       | OK | OK | OK | OK |
| Pause/Resume VM   | OK | OK | OK | OK |
| Old/Live Migrate VM | OK | [#1120](https://github.com/kimchi-project/kimchi/issues/1120) | OK | OK |
| Screenshot          | OK | OK | OK | OK |
| VNC / Spice / Serial Console   | OK | OK | OK | OK |
| Processors utilization stats   | OK | OK | OK | OK |
| Memory utilization stats       | OK | OK | OK | OK |
| Storage IO stats               | OK | OK | OK | OK |
| Disk IO stats                  | OK | OK | OK | OK |
| Edit running VM  | OK | [#1024](https://github.com/kimchi-project/kimchi/issues/1024) [#1028](https://github.com/kimchi-project/kimchi/issues/1028) [#1044](https://github.com/kimchi-project/kimchi/issues/1044) | OK | OK |
| Edit powered off VM  | OK | OK | OK | OK |