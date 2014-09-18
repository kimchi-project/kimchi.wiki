<style>
.blocker {
    background-color: rgb(255,128,128);
}
.minor {
    background-color: rgb(255,255,128);
}
.pass {
    background-color: rgb(128,255,128);
}
</style>

1.2 Release Text Matrix
=======================
Please, make sure to test on different browsers (Firefox, IE, Chrome) and also on mobile ones.

| Item                          | RHEL 6.5   | Fedora 20 | Ubuntu 14.04 | openSUSE 13.1 | 
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
| **Build/Install** |
| autogen                       | PASS | PASS |      PASS    |   PASS    |
| make                          | PASS | PASS |          PASS|   PASS    |
| make check                    |      | [#450](https://github.com/kimchi-project/kimchi/issues/450) |         #441 #433  |   PASS    |
| make rpm / make deb           |      | PASS |      PASS    |   PASS    |
| rpm / deb install             |      | [#456](https://github.com/kimchi-project/kimchi/issues/456) |    PASS      |   PASS    |
| rpm / deb uninstall             |      | PASS |    PASS      |     |
| autogen from dist tarball     |      | PASS |          |   PASS    |
| make from dist tarball        |      | PASS |          |   PASS    |
| make check from dist tarball  |      | [#450](https://github.com/kimchi-project/kimchi/issues/450) |          |   PASS    |
| make rpm from dist tarball    |      | PASS |          |   PASS    |
| service kimchid start         | PASS | PASS |   #442       |   PASS    |
| **Authentication** |
| Authenticate as root          | PASS | [#414](https://github.com/kimchi-project/kimchi/issues/414) |  PASS        |   PASS    |
| Authenticate as non-root      | PASS | [#414](https://github.com/kimchi-project/kimchi/issues/414) |    PASS      |   PASS    |
| Authenticate with invalid user/pwd    | Pass | PASS |    PASS      |      |
| Change language at login      | PASS | PASS |  PASS        |   PASS    |
| Logout (in all tabs)          | PASS | [#420](https://github.com/kimchi-project/kimchi/issues/420) |      PASS    |   #420    |
| **Peers** |
| Discover Kimchi peers         |    |       | #443, #444, #445         |           |
| **Host Tab** |
| Host information              |PASS| PASS |   PASS       |   PASS    |
| CPU Usage display             |PASS| PASS |    PASS      |   PASS    |
| Memory Usage display          |PASS| PASS |   PASS       |   PASS    |
| Network bandwidth display     |PASS| PASS |   PASS       |   PASS    |
| Disk bandwidth display        |PASS| PASS |   PASS       |   PASS    |
| Reboot / Shutdown             |PASS| PASS |   PASS       |           |
| Debug Reports                 |#421| [#415](https://github.com/kimchi-project/kimchi/issues/415) |          |(disabled) |
| Software Update               |PASS| PASS |          |   #430    |
| Repository Management         |#421| [#416](https://github.com/kimchi-project/kimchi/issues/416) |          |(disabled) |
| **Guests Tab** |
| Create VM                     |Passed| PASS |    PASS      |   PASS    |
| Start VM                      |Passed| PASS |    PASS      |   PASS    |
| Stop VM                       |Passed| PASS |    PASS      |   PASS    |
| Delete VM                     |Passed| PASS |          |   PASS    |
| Restart VM                    |Passed| PASS |    PASS      |   PASS    |
| Edit VM                       |      | PASS |          |   PASS    |
| Manage VM storages            |Passed| [#440](https://github.com/kimchi-project/kimchi/issues/440), [#451](https://github.com/kimchi-project/kimchi/issues/451), [#455](https://github.com/kimchi-project/kimchi/issues/455) |    #449       |           |
| Manage VM networks            | #446 | [#439](https://github.com/kimchi-project/kimchi/issues/439) |          |           |
| Manage VM permissions         |    | [#435](https://github.com/kimchi-project/kimchi/issues/435), [#439](https://github.com/kimchi-project/kimchi/issues/439) |          |           |
| Screenshot                    |Passed| PASS |    PASS      |    PASS   |
| VNC / Spice                   | #427 |      |          |    PASS   |
| CPU Usage display             |Passed| PASS |         |    PASS   |
| Network bandwidth display     |Passed|      |          |    PASS   |
| Disk bandwidth display        |Passed| PASS |          |    PASS   |
| **Templates Tab**|
| New template from local ISO   |PASS| PASS |    PASS      |   PASS    |
| New template from local image |#422| [#417](https://github.com/kimchi-project/kimchi/issues/417), [#418](https://github.com/kimchi-project/kimchi/issues/418), [#419](https://github.com/kimchi-project/kimchi/issues/419) |   #418       |           |
| New template from remote URL  |#423| PASS |    PASS      |   #436    |
| Shallow scan choose file      |PASS| PASS |    PASS      |   PASS    |
| Shallow scan choose link      |PASS| PASS |    PASS      |   PASS    |
| Deep scan                     |PASS| PASS |    PASS      |   PASS    |
| Update template (all fields)  |#424| [#419](https://github.com/kimchi-project/kimchi/issues/419) |          |           |
| Delete template               |PASS|  PASS | PASS         |   PASS    |
| Clone template                |PASS|  PASS |  PASS        |   PASS    |
| **Storage Tab** |
| Deactivate/Activate pool      | Pass |       |          |   PASS    |
| View volumes for a pool       | #454 | [#458](https://github.com/kimchi-project/kimchi/issues/458) |          |   PASS    |
| Create a new dir pool         | Pass | [#457](https://github.com/kimchi-project/kimchi/issues/457) |          |   PASS    |
| Create a new nfs pool         | Pass | [#457](https://github.com/kimchi-project/kimchi/issues/457) |          |   PASS    |
| Create a new logical pool     | Pass | [#457](https://github.com/kimchi-project/kimchi/issues/457) |          |   PASS    |
| Extend a logical pool         | Pass |       |          |   #431    |
| Create a new iSCSI pool       | Pass | [#457](https://github.com/kimchi-project/kimchi/issues/457) |          |   #432    |
| Create a new SCSI FC pool     |      | [#457](https://github.com/kimchi-project/kimchi/issues/457) |          |           |
| Download file to a pool       | #447 |       |          |           |
| Upload file to a pool         | (disabled) | (disabled) | (disabled) | (disabled) |
| Delete a pool                 | #434 |       |          |   PASS    |
| **Network Tab** |
| Create new bridged network      | #426 |       |          |   #426    |
| Create new bridged VLAN network | #425 |       |          |   #429    |
| Create new isolated network     | Pass |       |          |   PASS    |
| Create new NAT network          | Pass |       |          |   PASS    |
| Deactivate/Activate network     | Pass | [#438](https://github.com/kimchi-project/kimchi/issues/438) |          |   PASS    |
| Delete network                  | Pass |       |          |   PASS    |