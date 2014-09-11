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
| autogen                       |      | PASS |          |   PASS    |
| make                          |      | PASS |          |   PASS    |
| make check                    |      |      |          |           |
| make rpm / make deb           |      | PASS |          |   PASS    |
| rpm / deb install             |      | PASS |          |   PASS    |
| autogen from dist tarball     |      | PASS |          |   PASS    |
| make from dist tarball        |      | PASS |          |   PASS    |
| make check from dist tarball  |      |      |          |           |
| make rpm from dist tarball    |      | PASS |          |   PASS    |
| service kimchid start         |      | PASS |          |           |
| **Authentication** |
| Authenticate as root          |    | [#414](https://github.com/kimchi-project/kimchi/issues/414) |          |           |
| Authenticate as non-root      |    | [#414](https://github.com/kimchi-project/kimchi/issues/414) |          |           |
| Change language at login      |    | PASS |          |           |
| Logout (in all tabs)          |    | PASS |          |           |
| **Peers** |
| Discover Kimchi peers         |    |       |          |           |
| **Host Tab** |
| Host information              |    | PASS |          |           |
| CPU Usage display             |    | PASS |          |           |
| Memory Usage display          |    | PASS |          |           |
| Network bandwidth display     |    | PASS |          |           |
| Disk bandwidth display        |    | PASS |          |           |
| Reboot / Shutdown             |    |       |          |           |
| Debug Reports                 |    | [#415](https://github.com/kimchi-project/kimchi/issues/415) |          |(disabled) |
| Software Update               |    |       |          |           |
| Repository Management         |    | [#416](https://github.com/kimchi-project/kimchi/issues/416) |          |(disabled) |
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
| New template from local ISO   |    |       |          |           |
| New template from local image |    |       |          |           |
| New template from remote URL  |    |       |          |           |
| Shallow scan choose file      |    |       |          |           |
| Shallow scan choose link      |    |       |          |           |
| Deep scan                     |    |       |          |           |
| Update template (all fields)  |    |       |          |           |
| Delete template               |    |       |          |           |
| Clone template                |    |       |          |           |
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