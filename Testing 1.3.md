<style>
.blocker {
    background-color: rgb(255,128,128);
}
.minor {
    background-color: rgb(255,255,128);
}
.pass {
    backgroubd-color: rgb(128,255,128);
}
</style>

1.2 Release Text Matrix
=======================
Please, make sure to test on different browsers (Firefox, IE, Chrome) and also on mobile ones.

| Item                          | RHEL 7   | Fedora 20 | Ubuntu 14.04 | openSUSE 13.1 | 
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
| **Build/Install** |
| autogen                       | PASS | PASS |          |   PASS    |
| make                          | PASS | PASS |          |   PASS    |
| make check                    |      |      |          |   PASS    |
| make rpm / make deb           |      | PASS |          |   PASS    |
| rpm / deb install             |      | PASS |          |   PASS    |
| autogen from dist tarball     |      | PASS |          |   PASS    |
| make from dist tarball        |      | PASS |          |   PASS    |
| make check from dist tarball  |      |      |          |   PASS    |
| make rpm from dist tarball    |      | PASS |          |   PASS    |
| service kimchid start         | PASS | PASS |          |           |
| **Authentication** |
| Authenticate as root          | PASS | [#414](https://github.com/kimchi-project/kimchi/issues/414) |          |           |
| Authenticate as non-root      | PASS | [#414](https://github.com/kimchi-project/kimchi/issues/414) |          |           |
| Change language at login      | PASS | PASS |          |           |
| Logout (in all tabs)          | PASS | PASS |          |           |
| **Peers** |
| Discover Kimchi peers         |    |       |          |           |
| **Host Tab** |
| Host information              |PASS| PASS |          |           |
| CPU Usage display             |PASS| PASS |          |           |
| Memory Usage display          |PASS| PASS |          |           |
| Network bandwidth display     |PASS| PASS |          |           |
| Disk bandwidth display        |PASS| PASS |          |           |
| Reboot / Shutdown             |    | PASS |          |           |
| Debug Reports                 |#421| [#415](https://github.com/kimchi-project/kimchi/issues/415) |          |(disabled) |
| Software Update               |PASS| PASS |          |           |
| Repository Management         |#421| [#416](https://github.com/kimchi-project/kimchi/issues/416) |          |(disabled) |
| **Guests Tab** |
| Create VM                     |    |       |          |           |
| Start VM                      |    |       |          |           |
| Stop VM                       |    |       |          |           |
| Delete VM                     |    |       |          |           |
| Restart VM                    |    |       |          |           |
| Edit VM                       |    |       |          |           |
| Manage VM storages            |    |       |          |           |
| Manage VM networks            |    |       |          |           |
| Manage VM permissions         |    |       |          |           |
| Screenshot                    |    |       |          |           |
| VNC / Spice                   |    |       |          |           |
| CPU Usage display             |    |       |          |           |
| Network bandwidth display     |    |       |          |           |
| Disk bandwidth display        |    |       |          |           |
| **Templates Tab**|
| New template from local ISO   |PASS| PASS |          |           |
| New template from local image |#422| [#417](https://github.com/kimchi-project/kimchi/issues/417), [#418](https://github.com/kimchi-project/kimchi/issues/418), [#419](https://github.com/kimchi-project/kimchi/issues/419) |          |           |
| New template from remote URL  |#423| PASS |          |           |
| Shallow scan choose file      |PASS| PASS |          |           |
| Shallow scan choose link      |PASS| PASS |          |           |
| Deep scan                     |PASS| PASS |          |           |
| Update template (all fields)  |#424| [#419](https://github.com/kimchi-project/kimchi/issues/419) |          |           |
| Delete template               |PASS|  PASS |          |           |
| Clone template                |PASS|  PASS |          |           |
| **Storage Tab** |
| Deactivate/Activate pool      |      |       |          |           |
| View volumes for a pool       |      |       |          |           |
| Create a new dir pool         |      |       |          |           |
| Create a new nfs pool         |      |       |          |           |
| Create a new logical pool     |      |       |          |           |
| Extend a logical pool         |      |       |          |           |
| Create a new iSCSI pool       |      |       |          |           |
| Create a new SCSI FC pool     |      |       |          |           |
| Download file to a pool       |      |       |          |           |
| Upload file to a pool         |      |       |          |           |
| Delete a pool                 |      |       |          |           |
| **Network Tab** |
| Create new bridged network      |      |       |          |           |
| Create new bridged VLAN network |      |       |          |           |
| Create new isolated network     |      |       |          |           |
| Create new NAT network          |      |       |          |           |
| Deactivate/Activate network     |      |       |          |           |
| Delete network                  |      |       |          |           |