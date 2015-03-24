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
| autogen                       | PASS | PASS |     PASS         | PASS      |
| make                          | PASS | PASS |    PASS          | PASS      |
| make check                    |      |      |                  |           |     
| make rpm / make deb           | PASS | PASS |  PASS            | PASS      |
| rpm / deb install             | PASS | PASS |    PASS          | PASS      |
| rpm / deb uninstall           | #496 | PASS |        PASS      | PASS      |
| autogen from dist tarball     | PASS | PASS |   PASS           | PASS      |
| make from dist tarball        | PASS | PASS |   PASS           | PASS      |
| make check from dist tarball  |      |      |                  |           |
| make rpm from dist tarball    | PASS | PASS |    PASS          | PASS      |
| service kimchid start         | PASS | PASS |     PASS         | PASS      |
|       **PAM Authentication**      |
| Authenticate as admin                | PASS | PASS |PASS              |           |
| Authenticate as user                 | PASS | PASS |    PASS          |           |
| Authenticate with invalid user/pwd   | PASS | PASS |   PASS           |           |
| Change language at login             | PASS | PASS |  PASS            |           |
| Logout                               | PASS | PASS |  PASS            |           |
|      **LDAP Authentication**      |
| Authenticate as admin                | PASS |      |     PASS         |           |
| Authenticate as user                 | PASS |      |     PASS         |           |
| Authenticate with invalid user/pwd   | PASS |      |     PASS         |           |
| Change language at login             | PASS |      |     PASS         |           |
| Logout                               | PASS |      |      PASS        |           |
|       **Peers**         |
| Discover Kimchi peers         |      |      |                  |           |
|      **Host Tab**       |
| Host information              | PASS | PASS |                  |           |
| CPU Usage display             | PASS | PASS |     PASS         |           |
| Memory Usage display          | PASS | PASS |     PASS         |           |
| Network bandwidth display     | PASS | PASS |     PASS         |           |
| Disk bandwidth display        | PASS | PASS |        PASS      |           |
| Reboot / Shutdown             | #510 | PASS |       PASS       |           |
| Software Update               | #618 |      |   PASS           |           |
|     **Debug Reports**    |
| Create debug report           | PASS | PASS |  #609            | (disabled) |
| Rename debug report           | PASS | PASS |              | (disabled) |
| Delete debug report           | PASS | PASS |              | (disabled) |
| Download debug report         | PASS | PASS |              | (disabled) |
|     **Repository Management**     |
| Add new repository            | PASS | PASS |     PASS         | (disabled) |             
| Edit repository               | PASS | PASS |     PASS         | (disabled) |
| Enable/Disable repository     | PASS | PASS |     PASS         | (disabled) |
| Delete repository             | PASS | PASS |     PASS         | (disabled) |
|       **Network Tab**       |
| Create new bridged network      | PASS | PASS |    PASS          |           |
| Create new bridged VLAN network | #619 |      |              |           |
| Create new isolated network     | PASS | PASS |  PASS            |           |
| Create new NAT network          | PASS | PASS |   PASS           |           |
| Deactivate/Activate network     | PASS | PASS |    PASS          |           |
| Delete network                  | PASS | PASS |     PASS         |           |
|       **Storage Tab**      |
| Deactivate/Activate pool      | PASS       | PASS |   PASS         |            |
| View volumes for a pool       | PASS       | PASS |   PASS         |            |
| Create a new dir pool         | PASS       | PASS |  PASS          |            |
| Create a new NFS pool         |            |            |            |            |
| Create a new logical pool     | PASS       | PASS |   #623         |            |
| Extend a logical pool         | #612       | [#612](https://github.com/kimchi-project/kimchi/issues/612) |            |            |
| Create a new iSCSI pool       | PASS       |            |    PASS    |            |
| Create a new SCSI FC pool     | --         |            |            |            |
| Download file to a pool       | PASS       | PASS |    #624        |            |
| Upload file to a pool         | (disabled) | (disabled) | (disabled) | (disabled) |
| Delete a pool                 | PASS       | PASS |    PASS        |            |
|       **Templates Tab**        |
| New template from local ISO   | PASS       | PASS |     PASS         |           |
| New template from local img   | PASS       | PASS |     PASS         |           |
| New template from remote URL  | (disabled) | PASS |     PASS         |           |
| Shallow scan choose file      | PASS       | PASS |    PASS          |           |
| Shallow scan choose link      | PASS       | PASS |     PASS         |           |
| Deep scan                     | PASS       | PASS |      PASS        |           |
| Update template (all fields)  | PASS       | PASS |                  |           |
| Delete template               | PASS       | PASS |    PASS          |           |
| Clone template                | PASS       | PASS |   PASS           |           |
|       **Guests Tab**       |
| Create VM based on local ISO       | PASS | PASS |    PASS          |           |
| Create VM based on local img       | PASS |      |     PASS         |           |
| Create VM based on remote ISO      | ---- | PASS |     PASS         |           |
| Start VM                           | PASS | PASS |      PASS        |           |
| Stop VM                            | PASS | PASS |       PASS       |           |
| Delete VM                          | PASS | PASS |       PASS       |           |
| Restart VM                         | PASS | PASS |      PASS        |           |
| Clone VM                           |      | PASS |    #628         |           |
| Screenshot                         | PASS | PASS |    PASS          |           |
| VNC / Spice                        | PASS | PASS |   PASS           |           |
| CPU Usage display                  | PASS | PASS |     PASS         |           |
| Network bandwidth display          | PASS | PASS |     PASS         |           |
| Disk bandwidth display             | PASS | PASS |     PASS         |           |
| Edit running VM (all fields)       |      |      |   PASS           |           |
| Edit powered off VM (all fields)   | PASS |      |    PASS          |           |
| Manage VM storages                 | PASS | PASS |    PASS          |           |
| Hot plug VM storages               | PASS | PASS |     PASS         |           |
| Manage VM PCI passthrough storages |      |      |              |           |
| Manage VM networks                 | PASS |      |  PASS            |           |
| Manage VM permissions on PAM       | PASS | PASS |  PASS            |           |
| Manage VM permissions on LDAP      | PASS |      |     PASS         |           |
| Manage VM snapshots                | #626 | [#626](https://github.com/kimchi-project/kimchi/issues/626) |              |           |
