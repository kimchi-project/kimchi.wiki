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

1.4.1 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | RHEL 7.1 | Fedora 21 | Ubuntu 14.10 | openSUSE 13.2 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
|         **Build/Install**         |
| autogen                       | PASS | PASS |     PASS         |           |
| make                          | PASS | PASS |    PASS          |           |
| make check                    | #597 |      |                  |           |     
| make rpm / make deb           | PASS | PASS |  PASS            |           |
| rpm / deb install             | PASS | PASS |    PASS          |           |
| rpm / deb uninstall           | #615 | PASS |        PASS      |           |
| autogen from dist tarball     | PASS | PASS |   PASS           |           |
| make from dist tarball        | PASS | PASS |   PASS           |           |
| make check from dist tarball  | #597 |      |                  |           |
| make rpm from dist tarball    | PASS | PASS |    PASS          |           |
| service kimchid start         | PASS | PASS |     PASS         |           |
|       **PAM Authentication**      |
| Authenticate as admin                | PASS | PASS |PASS              |           |
| Authenticate as user                 | PASS | PASS |    PASS          |           |
| Authenticate with invalid user/pwd   | PASS | PASS |   PASS           |           |
| Change language at login             | PASS | PASS |  PASS            |           |
| Logout                               | PASS | PASS |  PASS            |           |
|      **LDAP Authentication**      |
| Authenticate as admin                | PASS |      |              |           |
| Authenticate as user                 | PASS |      |              |           |
| Authenticate with invalid user/pwd   | PASS |      |              |           |
| Change language at login             | PASS |      |              |           |
| Logout                               | PASS |      |              |           |
|       **Peers**         |
| Discover Kimchi peers         |      |      |    #614          |           |
|      **Host Tab**       |
| Host information              |      | PASS |     #607         |           |
| CPU Usage display             |      | PASS |     PASS         |           |
| Memory Usage display          |      | PASS |     PASS         |           |
| Network bandwidth display     |      | PASS |     PASS         |           |
| Disk bandwidth display        |      | PASS |        PASS      |           |
| Reboot / Shutdown             |      | PASS |       PASS       |           |
| Software Update               |      |      |   PASS           |           |
|     **Debug Reports**    |
| Create debug report           |      | PASS |  #609            | (disabled) |
| Rename debug report           |      | PASS |              | (disabled) |
| Delete debug report           |      | PASS |              | (disabled) |
| Download debug report         |      | PASS |              | (disabled) |
|     **Repository Management**     |
| Add new repository            |      | PASS |     PASS         | (disabled) |             
| Edit repository               |      | PASS |     PASS         | (disabled) |
| Enable/Disable repository     |      | PASS |     PASS         | (disabled) |
| Delete repository             |      | PASS |      PASS        | (disabled) |
|       **Network Tab**       |
| Create new bridged network      |      | PASS |              |           |
| Create new bridged VLAN network |      |      |              |           |
| Create new isolated network     |      | PASS |              |           |
| Create new NAT network          |      | PASS |              |           |
| Deactivate/Activate network     |      | PASS |              |           |
| Delete network                  |      | PASS |              |           |
|       **Storage Tab**      |
| Deactivate/Activate pool      |            | PASS |            |            |
| View volumes for a pool       |            | PASS |            |            |
| Create a new dir pool         |            | PASS |            |            |
| Create a new NFS pool         |            |            |            |            |
| Create a new logical pool     |            | PASS |            |            |
| Extend a logical pool         |            | [#612](https://github.com/kimchi-project/kimchi/issues/612) |            |            |
| Create a new iSCSI pool       |            |            |            |            |
| Create a new SCSI FC pool     |            |            |            |            |
| Download file to a pool       |            | PASS |            |            |
| Upload file to a pool         | (disabled) | (disabled) | (disabled) | (disabled) |
| Delete a pool                 |            | PASS |            |            |
|       **Templates Tab**        |
| New template from local ISO   |            | PASS |     PASS         |           |
| New template from local img   |            | PASS |     PASS         |           |
| New template from remote URL  | (disabled) | PASS |     PASS         |           |
| Shallow scan choose file      |            | PASS |    PASS          |           |
| Shallow scan choose link      |            | PASS |     PASS         |           |
| Deep scan                     |            | PASS |      PASS        |           |
| Update template (all fields)  |            | PASS |              |           |
| Delete template               |            | PASS |              |           |
| Clone template                |            | PASS |              |           |
|       **Guests Tab**       |
| Create VM based on local ISO       |      |      |    PASS          |           |
| Create VM based on local img       |      |      |     PASS         |           |
| Create VM based on remote ISO      | ---- |      |     PASS         |           |
| Start VM                           |      |      |      PASS        |           |
| Stop VM                            |      |      |       PASS       |           |
| Delete VM                          |      |      |       PASS       |           |
| Restart VM                         |      |      |              |           |
| Clone VM                           |      |      |              |           |
| Screenshot                         |      |      |    PASS          |           |
| VNC / Spice                        |      |      |   PASS           |           |
| CPU Usage display                  |      |      |     PASS         |           |
| Network bandwidth display          |      |      |     PASS         |           |
| Disk bandwidth display             |      |      |     PASS         |           |
| Edit running VM (all fields)       |      |      |              |           |
| Edit powered off VM (all fields)   |      |      |              |           |
| Manage VM storages                 |      |      |              |           |
| Hot plug VM storages               |      |      |              |           |
| Manage VM PCI passthrough storages |      |      |              |           |
| Manage VM networks                 |      |      |              |           |
| Manage VM permissions on PAM       |      |      |              |           |
| Manage VM permissions on LDAP      |      |      |              |           |
| Manage VM snapshots                |      |      |              |           |
