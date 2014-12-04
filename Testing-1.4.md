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

1.4 Release Text Matrix
=======================
Please, make sure to test on different browsers (Firefox, IE, Chrome) and also on mobile ones.

| Item                          | RHEL 7 | Fedora 20 | Ubuntu 14.10 | openSUSE 13.2 | 
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
| **Build/Install** |
| autogen                       | PASS | PASS |     PASS     |  PASS     |
| make                          | PASS | PASS |    PASS      |  PASS     |
| make check                    | #493 | [#450](https://github.com/kimchi-project/kimchi/issues/450), [#493](https://github.com/kimchi-project/kimchi/issues/493), [#507](https://github.com/kimchi-project/kimchi/issues/507), [#509](https://github.com/kimchi-project/kimchi/issues/509) |  [#506](https://github.com/kimchi-project/kimchi/issues/506)       |#502 #504
| make rpm / make deb           | PASS | PASS |     PASS     |  PASS     |
| rpm / deb install             | PASS | [#456](https://github.com/kimchi-project/kimchi/issues/456) |  PASS        |  PASS     |
| rpm / deb uninstall           | #496 |  [#496](https://github.com/kimchi-project/kimchi/issues/496) | #496|  PASS     |
| autogen from dist tarball     | PASS | PASS |  PASS        |  PASS     |
| make from dist tarball        | PASS | PASS |   PASS       |  PASS     |
| make check from dist tarball  | #493 | [#450](https://github.com/kimchi-project/kimchi/issues/450), [#493](https://github.com/kimchi-project/kimchi/issues/493), [#507](https://github.com/kimchi-project/kimchi/issues/507), [#509](https://github.com/kimchi-project/kimchi/issues/509) |   [#515](https://github.com/kimchi-project/kimchi/issues/515)       |       |
| make rpm from dist tarball    | PASS | [#508](https://github.com/kimchi-project/kimchi/issues/508) |      PASS    |  PASS     |
| service kimchid start         | PASS | PASS |   [#529](https://github.com/kimchi-project/kimchi/issues/529)       |       |
| **Authentication** |
| Authenticate as admin (PAM and LDAP) | PASS | [#474](https://github.com/kimchi-project/kimchi/issues/474) |  [#531](https://github.com/kimchi-project/kimchi/issues/531) [#532](https://github.com/kimchi-project/kimchi/issues/532)       |       |
| Authenticate as user (PAM and LDAP)  | #495 | [#474](https://github.com/kimchi-project/kimchi/issues/474), [#495](https://github.com/kimchi-project/kimchi/issues/495) |    [#531](https://github.com/kimchi-project/kimchi/issues/531)        |       |
| Authenticate with invalid user/pwd   | PASS | PASS |  PASS        |       |
| Change language at login             | PASS | PASS |  PASS        |       |
| Logout (in all tabs)                 | PASS | PASS |  PASS        |       |
| **Peers** |
| Discover Kimchi peers                | PASS |  |          |       |
| **Host Tab** |
| Host information              | PASS | PASS |  PASS        |       |
| CPU Usage display             | PASS | PASS |  PASS        |       |
| Memory Usage display          | PASS | PASS | [#533](https://github.com/kimchi-project/kimchi/issues/533)       |       |
| Network bandwidth display     | PASS | PASS |  PASS        |       |
| Disk bandwidth display        | PASS | PASS |   PASS       |       |
| Reboot / Shutdown             |   | [#510](https://github.com/kimchi-project/kimchi/issues/510) |          |       |
| Debug Reports                 | PASS | [#511](https://github.com/kimchi-project/kimchi/issues/511) |   PASS       |(disabled) |
| Software Update               | #512 | [#512](https://github.com/kimchi-project/kimchi/issues/512) |          |       |
| Repository Management         | #519 | [#461](https://github.com/kimchi-project/kimchi/issues/461), [#514](https://github.com/kimchi-project/kimchi/issues/514), [#519](https://github.com/kimchi-project/kimchi/issues/519) |          |(disabled) |
| **Guests Tab** |
| Create VM                     | PASS | PASS |          |       |
| Start VM                      | PASS | [#492](https://github.com/kimchi-project/kimchi/issues/492) |          |       |
| Stop VM                       | PASS | PASS |          |       |
| Delete VM                     | PASS | PASS |          |       |
| Restart VM                    | PASS | PASS |          |       |
| Clone VM                      | PASS |  |          |       |
| Edit VM                       | PASS | [#490](https://github.com/kimchi-project/kimchi/issues/490), [#526](https://github.com/kimchi-project/kimchi/issues/526) |          |       |
| Manage VM storages            | #523 #524 |  |          |       |
| Hot plug VM storages          | #523 #524 |  |          |       |
| Manage VM PCI passthrough storages | #479 |  |          |       |
| Manage VM networks            | #491 |  |          |       |
| Manage VM permissions (PAM)   | PASS |  |          |       |
| Manage VM permissions (LDAP)  | PASS |  |          |       |
| Manage VM snapshots           | PASS | [#527](https://github.com/kimchi-project/kimchi/issues/527) |          |       |
| Screenshot                    | PASS |  |          |       |
| VNC / Spice                   | #492 |  |          |       |
| CPU Usage display             | PASS |  |          |       |
| Network bandwidth display     | PASS |  |          |       |
| Disk bandwidth display        | PASS |  |          |       |
| **Templates Tab**|
| New template from local ISO   | PASS | PASS |          |       |
| New template from local image | PASS |  |          |       |
| New template from remote URL  | (disabled) | PASS |          |       |
| Shallow scan choose file      | PASS | PASS |          |       |
| Shallow scan choose link      | PASS | PASS |          |       |
| Deep scan                     | PASS | PASS |          |       |
| Update template (all fields)  | PASS | [#520](https://github.com/kimchi-project/kimchi/issues/520), [#522](https://github.com/kimchi-project/kimchi/issues/522) |          |       |
| Delete template               | PASS | PASS |          |       |
| Clone template                | PASS | PASS |          |       |
| **Storage Tab** |
| Deactivate/Activate pool      | PASS |  |          |       |
| View volumes for a pool       | PASS |  |          |       |
| Create a new dir pool         | PASS |  |          |       |
| Create a new NFS pool         | PASS |  |          |       |
| Create a new logical pool     | PASS |  |          |       |
| Extend a logical pool         | #521 |  |          |       |
| Create a new iSCSI pool       | PASS |  |          |       |
| Create a new SCSI FC pool     |  --  |  |          |       |
| Download file to a pool       | #518 |  |          |       |
| Upload file to a pool         | (disabled) | (disabled) | (disabled) | (disabled) |
| Delete a pool                 | PASS |  |          |       |
| **Network Tab** |
| Create new bridged network      | PASS |       |          |       |
| Create new bridged VLAN network |  |       |          |       |
| Create new isolated network     | PASS |       |          |       |
| Create new NAT network          | PASS |       |          |       |
| Deactivate/Activate network     | PASS |       |          |       |
| Delete network                  | PASS |       |          |       |