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

This table was copied from 2.3. Please, make sure that old issues are solved.

| Item                          | RHEL 7.2 Server | Fedora 24 | Ubuntu 16.10 | openSUSE 42.2 LEAP | CentOS 7 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:-----:|
|         **Build/Install**         |
| autogen                       | OK | OK | OK | OK | OK |
| make                          | OK | OK | OK | OK | OK |
| make check                    | [Wok #160](https://github.com/kimchi-project/wok/issues/160) | [#1002](https://github.com/kimchi-project/kimchi/issues/1002) | [#1031] (https://github.com/kimchi-project/kimchi/issues/1031) |    | [#1003](https://github.com/kimchi-project/kimchi/issues/1003) | [#1002](https://github.com/kimchi-project/kimchi/issues/1002) |
| make rpm / make deb           | OK | OK | OK | OK | OK |
| rpm / deb install             | OK | OK | OK | OK | OK |
| rpm / deb uninstall           | OK | OK | OK | OK | OK |
| autogen from dist tarball     | OK | OK | OK | OK | OK |
| make from dist tarball        | OK | OK | OK | OK | OK |
| make check from dist tarball  | [#1003](https://github.com/kimchi-project/kimchi/issues/1003) [Wok #168](https://github.com/kimchi-project/wok/issues/168) |[#1002](https://github.com/kimchi-project/kimchi/issues/1002)| [#1031] (https://github.com/kimchi-project/kimchi/issues/1031) | [#1004](https://github.com/kimchi-project/kimchi/issues/1004) | [#1002](https://github.com/kimchi-project/kimchi/issues/1002) |
| make rpm from dist tarball    | OK |[#1034](https://github.com/kimchi-project/kimchi/issues/1034)| OK | OK | OK |
| service wokd start            | [#1023](https://github.com/kimchi-project/kimchi/issues/1023) | OK | OK | OK | OK |
| **Peers** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| Discover Kimchi peers         |      |      | [#1032] (https://github.com/kimchi-project/kimchi/issues/1032) |    |    |
| **Network Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| View help page                  | OK | OK | OK | OK |
| Create new isolated network     | OK | OK | OK | OK | OK |
| Create new NAT network          | OK | OK | OK | OK | OK |
| Create new macvtap network      | OK | OK | OK | OK | OK |
| Create new passthrough network  | OK | OK *1 | OK | OK | OK |
| Create new VEPA network         | OK | OK *1 | OK | OK | OK |
| Create new bridged network      | OK | OK *1 | OK | OK | [#650](https://github.com/kimchi-project/kimchi/issues/650) [#858](https://github.com/kimchi-project/kimchi/issues/858) |
| Create new VLAN bridged network | OK | OK | OK | OK | [#650](https://github.com/kimchi-project/kimchi/issues/650) [#858](https://github.com/kimchi-project/kimchi/issues/858) |
| Deactivate/Activate network (for each network type)   | OK | OK | OK | OK | OK |
| Edit network (for each network type)                  | [#1008](https://github.com/kimchi-project/kimchi/issues/1008) [#1030](https://github.com/kimchi-project/kimchi/issues/1030) [#1033](https://github.com/kimchi-project/kimchi/issues/1033) | OK | OK | OK | [#1006](https://github.com/kimchi-project/kimchi/issues/1006) [#1008](https://github.com/kimchi-project/kimchi/issues/1008) |
| Delete network (for each network type)  | [#1030](https://github.com/kimchi-project/kimchi/issues/1030) | OK | OK | OK | OK |
| Filter network view             | OK | OK | OK | OK | OK |
| **Storage Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| View help page          | OK | OK | OK | OK | OK |
| Create DIR pool         | OK | OK | OK | OK | OK |
| Create NFS pool         | OK | OK | OK | OK | OK |
| Create logical pool     | OK | OK | OK | [#1011](https://github.com/kimchi-project/kimchi/issues/1011) | OK |
| Create iSCSI pool       |    | N/A | N/A | N/A | OK |
| Create SCSI FC pool     |    | N/A | N/A | N/A | N/A |
| Extend a logical pool   | [#521](https://github.com/kimchi-project/kimchi/issues/521) |[#521](https://github.com/kimchi-project/kimchi/issues/521)| OK | [#1011](https://github.com/kimchi-project/kimchi/issues/1011) | [#521](https://github.com/kimchi-project/kimchi/issues/521) |
| Deactivate/Activate pool (for each pool type) | OK | OK | OK | OK | OK |
| Filter storage pool view                      | OK | OK | OK | OK | OK |
| List storage volumes - List view (for each pool type)    | [#1036](https://github.com/kimchi-project/kimchi/issues/1036) | OK | OK | OK | OK |
| List storage volumes - Gallery view (for each pool type) | [#1036](https://github.com/kimchi-project/kimchi/issues/1036) | OK | OK | OK | OK |
| Filter storage volumes in both view mode          | OK | OK | OK | OK | OK |
| Delete pool (for each pool type)                  | [#695](https://github.com/kimchi-project/kimchi/issues/695) |[#1042](https://github.com/kimchi-project/kimchi/issues/1042)| OK | OK | OK |
| Add new volume (remote URL) to DIR pool           | OK | OK | OK | OK | OK |
| Add new volume (upload file) to DIR pool          | OK | OK | OK | OK | OK |
| Add new volume (remote URL) to NFS pool           | [#1035](https://github.com/kimchi-project/kimchi/issues/1035) | OK | OK | OK | OK |
| Add new volume (upload file) to NFS pool          | [#1035](https://github.com/kimchi-project/kimchi/issues/1035) | OK | OK | OK | OK |
| Add new volume (remote URL) to logical  pool      | OK | OK | OK | OK | OK |
| Add new volume (upload file) to logical pool      | [#1038](https://github.com/kimchi-project/kimchi/issues/1038) | OK | OK | OK | [#1017](https://github.com/kimchi-project/kimchi/issues/1017) |
| Increase storage volume size (for each pool type) | OK |[#1016](https://github.com/kimchi-project/kimchi/issues/1016) [#1018](https://github.com/kimchi-project/kimchi/issues/1018)| OK | OK | [#1016](https://github.com/kimchi-project/kimchi/issues/1016) [#1018](https://github.com/kimchi-project/kimchi/issues/1018) [#1019](https://github.com/kimchi-project/kimchi/issues/1019) |
| Reduce storage volume size (for each pool type)   | OK |[#1016](https://github.com/kimchi-project/kimchi/issues/1016) [#1018](https://github.com/kimchi-project/kimchi/issues/1018)| OK | OK | [#1006](https://github.com/kimchi-project/kimchi/issues/1016) [#1018](https://github.com/kimchi-project/kimchi/issues/1018) [#1019](https://github.com/kimchi-project/kimchi/issues/1019) |
| Clone storage volume (for each pool type)         | OK | OK | OK | OK | [#1019](https://github.com/kimchi-project/kimchi/issues/1019) |
| Wipe storage volume (for each pool type)          | OK | OK | OK | OK | OK |
| Delete storage volume (for each pool type)        | OK | OK | OK | OK | [#1019](https://github.com/kimchi-project/kimchi/issues/1019) |
| Perform action in multiple storage volumes        | OK | OK | OK | [#1025](https://github.com/kimchi-project/kimchi/issues/1025)   | OK |
| **Templates Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| View help page                        | OK | OK | OK | OK | OK |
| View templates in List view           | OK | OK | OK | OK | OK |
| View templates in Gallery view        | OK | OK | OK | [#1027](https://github.com/kimchi-project/kimchi/issues/1027) | OK |
| Filter templates in both view mode    | OK | OK | OK | OK | OK |
| Sort templates in both view mode      | OK | OK | OK | OK | OK |
| Create Template from local ISO        | OK | OK | OK | OK | OK |
| Create Template from local img        | OK | OK | OK | OK | OK |
| Create Template from remote URL       | OK | OK | OK | OK | OK |
| Create netboot Template               | OK | OK | OK | OK | OK |
| Shallow scan choose file              | OK | OK | OK | OK | OK |
| Shallow scan choose link              | OK | OK | OK | OK | OK |
| Deep scan                             | OK | OK | OK | OK | [#1020](https://github.com/kimchi-project/kimchi/issues/1020) |
| Filter ISO/IMG when creating Template | OK | OK | OK | OK | OK |
| Update template (all fields)          | [#1040](https://github.com/kimchi-project/kimchi/issues/1040) [#1041](https://github.com/kimchi-project/kimchi/issues/1041) | OK | OK | OK | OK |
| Clone template                        | OK | OK | OK | OK | OK |
| Delete template                       | OK | OK | OK | OK | OK |
| **Guests Tab** | **RHEL 7.2 Server** | **Fedora 24** | **Ubuntu 16.04** | **openSUSE 42.1 LEAP** | **CentOS 7** |
| View help page                               | OK | OK | OK | OK | OK |
| View guests in List view                     | OK | OK | OK | OK | OK |
| View guests in Gallery view                  | OK | OK | OK | OK | OK |
| Filter guests in both view mode              | OK | OK | OK | OK | OK |
| Create VM based on local ISO                 | OK | OK | OK | OK | OK |
| Create VM based on local IMG                 | OK | OK | OK | OK | OK |
| Create VM based on remote ISO                | OK | OK | OK | OK | OK |
| Create VM based on netboot Template          | OK | OK | OK | OK | OK |
| Start VM (for each template type)            | [#1021](https://github.com/kimchi-project/kimchi/issues/1021) | OK | OK | OK | [#1021](https://github.com/kimchi-project/kimchi/issues/1021) |
| Shutdown VM                                  | OK | OK | OK | OK | OK |
| Delete VM                                    | OK | OK | OK | OK | OK |
| Restart VM                                   | OK | OK | OK | OK | OK |
| Clone VM (for each template type)            | OK | OK | OK | OK | [#1022](https://github.com/kimchi-project/kimchi/issues/1022) |
| Pause/Resume VM                              | OK | OK | OK | OK | OK |
| Old/Live Migrate VM (for each template type) | [#1007] (https://github.com/kimchi-project/kimchi/issues/1007)| [#1007] (https://github.com/kimchi-project/kimchi/issues/1007) |[#1007] (https://github.com/kimchi-project/kimchi/issues/1007)| [#1007] (https://github.com/kimchi-project/kimchi/issues/1007) | [#1007] (https://github.com/kimchi-project/kimchi/issues/1007) | [#1007] (https://github.com/kimchi-project/kimchi/issues/1007) |
| Screenshot (Gallery view)                    | OK | OK | OK | OK | OK |
| VNC / Spice / Serial Console                 | OK | OK | OK | OK | OK |
| Processors utilization stats                 | OK | OK | OK | OK | OK |
| Memory utilization stats                     | OK | OK | OK | OK | OK |
| Storage IO stats                             | OK | OK | OK | OK | OK |
| Disk IO stats                                | OK | OK | OK | OK | OK |
| Edit running VM (all fields)                 | [#1029](https://github.com/kimchi-project/kimchi/issues/1029) [#1044](https://github.com/kimchi-project/kimchi/issues/1044) | [#1039](https://github.com/kimchi-project/kimchi/issues/1039) | OK | OK | [#1024](https://github.com/kimchi-project/kimchi/issues/1024) [#1028](https://github.com/kimchi-project/kimchi/issues/1028) [#1029](https://github.com/kimchi-project/kimchi/issues/1029) |
| Edit powered off VM (all fields)             | [#1026](https://github.com/kimchi-project/kimchi/issues/1026) | OK | OK | OK | [#1026](https://github.com/kimchi-project/kimchi/issues/1026) |

*1: [Safari issue #1037](https://github.com/kimchi-project/kimchi/issues/1037)