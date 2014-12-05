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
| make check                    | #493 | [#450](https://github.com/kimchi-project/kimchi/issues/450), [#493](https://github.com/kimchi-project/kimchi/issues/493), [#504](https://github.com/kimchi-project/kimchi/issues/504), [#507](https://github.com/kimchi-project/kimchi/issues/507), [#509](https://github.com/kimchi-project/kimchi/issues/509) |  [#506](https://github.com/kimchi-project/kimchi/issues/506)       |[#504](https://github.com/kimchi-project/kimchi/issues/504), [#502](https://github.com/kimchi-project/kimchi/issues/502)
| make rpm / make deb           | PASS | PASS |     PASS     |  PASS     |
| rpm / deb install             | PASS | [#456](https://github.com/kimchi-project/kimchi/issues/456) |  PASS        |  PASS     |
| rpm / deb uninstall           | #496 |  [#496](https://github.com/kimchi-project/kimchi/issues/496) | #496|  PASS     |
| autogen from dist tarball     | PASS | PASS |  PASS        |  PASS     |
| make from dist tarball        | PASS | PASS |   PASS       |  PASS     |
| make check from dist tarball  | #493 | [#450](https://github.com/kimchi-project/kimchi/issues/450), [#493](https://github.com/kimchi-project/kimchi/issues/493), [#504](https://github.com/kimchi-project/kimchi/issues/504), [#507](https://github.com/kimchi-project/kimchi/issues/507), [#509](https://github.com/kimchi-project/kimchi/issues/509) |   [#515](https://github.com/kimchi-project/kimchi/issues/515)       |  [#504](https://github.com/kimchi-project/kimchi/issues/504), [#502](https://github.com/kimchi-project/kimchi/issues/502)     |
| make rpm from dist tarball    | PASS | PASS |      PASS    |  PASS     |
| service kimchid start         | PASS | PASS |   [#529](https://github.com/kimchi-project/kimchi/issues/529)       |   PASS    |
| **Authentication** |
| Authenticate as admin (PAM and LDAP) | PASS | [#474](https://github.com/kimchi-project/kimchi/issues/474), [#538](https://github.com/kimchi-project/kimchi/issues/538) |  [#531](https://github.com/kimchi-project/kimchi/issues/531) [#532](https://github.com/kimchi-project/kimchi/issues/532)       | [#495](https://github.com/kimchi-project/kimchi/issues/495)      |
| Authenticate as user (PAM and LDAP)  | #495 | [#474](https://github.com/kimchi-project/kimchi/issues/474), [#495](https://github.com/kimchi-project/kimchi/issues/495), [#538](https://github.com/kimchi-project/kimchi/issues/538) |    [#531](https://github.com/kimchi-project/kimchi/issues/531)        | [#538](https://github.com/kimchi-project/kimchi/issues/538)      |
| Authenticate with invalid user/pwd   | PASS | [#538](https://github.com/kimchi-project/kimchi/issues/538) |  PASS        |  PASS     |
| Change language at login             | PASS | PASS |  PASS        |  PASS     |
| Logout (in all tabs)                 | PASS | PASS |  PASS        |  PASS     |
| **Peers** |
| Discover Kimchi peers                | PASS |  |          |  PASS     |
| **Host Tab** |
| Host information              | PASS | PASS |  PASS        | PASS      |
| CPU Usage display             | PASS | PASS |  PASS        | PASS      |
| Memory Usage display          | PASS | PASS | [#533](https://github.com/kimchi-project/kimchi/issues/533)       |       |
| Network bandwidth display     | PASS | PASS |  PASS        |  PASS       |
| Disk bandwidth display        | PASS | PASS |   PASS       |  PASS     |
| Reboot / Shutdown             |   | [#510](https://github.com/kimchi-project/kimchi/issues/510) |          |  PASS     |
| Debug Reports                 | PASS | [#511](https://github.com/kimchi-project/kimchi/issues/511), #499(mobile) |   PASS       |(disabled) |
| Software Update               | #512 | [#512](https://github.com/kimchi-project/kimchi/issues/512) |     PASS     |  PASS     |
| Repository Management         | #519 | [#461](https://github.com/kimchi-project/kimchi/issues/461), [#514](https://github.com/kimchi-project/kimchi/issues/514), [#519](https://github.com/kimchi-project/kimchi/issues/519), #500(mobile) |   [#535](https://github.com/kimchi-project/kimchi/issues/535)       |(disabled) |
| **Guests Tab** |
| Create VM                     | PASS | PASS |       PASS   | PASS      |
| Start VM                      | PASS | [#549](https://github.com/kimchi-project/kimchi/issues/549) |   PASS       |  [#504](https://github.com/kimchi-project/kimchi/issues/504)     |
| Stop VM                       | PASS | PASS | PASS         | PASS      |
| Delete VM                     | PASS | PASS |    PASS      |  PASS     |
| Restart VM                    | PASS | [#549](https://github.com/kimchi-project/kimchi/issues/549) |     PASS     |  PASS     |
| Clone VM                      | PASS | [#539](https://github.com/kimchi-project/kimchi/issues/539) |    [#539](https://github.com/kimchi-project/kimchi/issues/539)      |  PASS     |
| Edit VM                       | PASS | [#490](https://github.com/kimchi-project/kimchi/issues/490), [#526](https://github.com/kimchi-project/kimchi/issues/526), #485(mobile) |          |  [#526](https://github.com/kimchi-project/kimchi/issues/526)     |
| Manage VM storages            | #523 #524 | [#523](https://github.com/kimchi-project/kimchi/issues/523) |  PASS        |  PASS     |
| Hot plug VM storages          | #523 #524 | [#523](https://github.com/kimchi-project/kimchi/issues/523) |  PASS        |   [#547](https://github.com/kimchi-project/kimchi/issues/547)    |
| Manage VM PCI passthrough storages | #479, #487(mobile) |#497  |          |       |
| Manage VM networks            | #491 | [#463](https://github.com/kimchi-project/kimchi/issues/463), [#491](https://github.com/kimchi-project/kimchi/issues/491), #503(mobile) |   [#541](https://github.com/kimchi-project/kimchi/issues/541)      |       |
| Manage VM permissions (PAM)   | PASS | [#545](https://github.com/kimchi-project/kimchi/issues/545) |   PASS       |   PASS    |
| Manage VM permissions (LDAP)  | PASS | [#545](https://github.com/kimchi-project/kimchi/issues/545) |   PASS       |   PASS    |
| Manage VM snapshots           | PASS | [#527](https://github.com/kimchi-project/kimchi/issues/527) IE:#477|   PASS       |   PASS    |
| Screenshot                    | PASS | PASS |     [#537](https://github.com/kimchi-project/kimchi/issues/537)     |  PASS     |
| VNC / Spice                   | PASS | #517(mobile) |     [#540](https://github.com/kimchi-project/kimchi/issues/540)     |  PASS     |
| CPU Usage display             | PASS | PASS |     PASS     |  PASS     |
| Network bandwidth display     | PASS | PASS |    PASS      |  PASS     |
| Disk bandwidth display        | PASS | PASS |    PASS      |  PASS     |
| **Templates Tab**|
| New template from local ISO   | PASS | PASS |    PASS      |   PASS    |
| New template from local image | PASS | [#536](https://github.com/kimchi-project/kimchi/issues/536) |    [#536](https://github.com/kimchi-project/kimchi/issues/536)      |   PASS    |  
| New template from remote URL  | (disabled) | PASS |  PASS        |  PASS     |
| Shallow scan choose file      | PASS | PASS |   PASS       |  PASS     |
| Shallow scan choose link      | PASS | PASS |    PASS      |  PASS     |
| Deep scan                     | PASS | PASS |    PASS      |  PASS     |
| Update template (all fields)  | PASS | [#520](https://github.com/kimchi-project/kimchi/issues/520), [#522](https://github.com/kimchi-project/kimchi/issues/522), #482(mobile), #481(mobile), #483(mobile)|          |       |
| Delete template               | PASS | PASS |   PASS       |  PASS     |
| Clone template                | PASS | PASS |    PASS      |  PASS     |
| **Storage Tab** |
| Deactivate/Activate pool      | PASS | PASS |    PASS      |  PASS     |
| View volumes for a pool       | PASS | PASS |     PASS     |  PASS     |
| Create a new dir pool         | PASS | PASS |    PASS      |  PASS     |
| Create a new NFS pool         | PASS | PASS |   [#542](https://github.com/kimchi-project/kimchi/issues/542)       |  PASS     |
| Create a new logical pool     | PASS | PASS |    PASS      |  PASS     |
| Extend a logical pool         | #521 |  |    PASS      |       |
| Create a new iSCSI pool       | PASS |  |    PASS      |       |
| Create a new SCSI FC pool     |  --  |  |   --       |       |
| Download file to a pool       | #518 | [#543](https://github.com/kimchi-project/kimchi/issues/543) | [#544](https://github.com/kimchi-project/kimchi/issues/544)  [#543](https://github.com/kimchi-project/kimchi/issues/543)       |       |
| Upload file to a pool         | (disabled) | (disabled), #498(mobile) | (disabled) | (disabled) |
| Delete a pool                 | PASS | PASS |  PASS        |   PASS    |
| **Network Tab** |
| Create new bridged network      | PASS | PASS |    PASS      |  PASS     |
| Create new bridged VLAN network |  | [#546](https://github.com/kimchi-project/kimchi/issues/546) |    PASS      |    PASS   |
| Create new isolated network     | PASS | PASS |  PASS        |  PASS     |
| Create new NAT network          | PASS | PASS |  PASS        |  PASS     |
| Deactivate/Activate network     | PASS | PASS |  PASS        |  PASS     |
| Delete network                  | PASS | PASS |   PASS       |  PASS     |