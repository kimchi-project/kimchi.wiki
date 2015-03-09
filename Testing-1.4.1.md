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
| autogen                       |      | PASS |              |           |
| make                          |      | PASS |              |           |
| make check                    |      |      |              |           |     
| make rpm / make deb           |      | PASS |              |           |
| rpm / deb install             |      | PASS |              |           |
| rpm / deb uninstall           |      | PASS |              |           |
| autogen from dist tarball     |      | PASS |              |           |
| make from dist tarball        |      | PASS |              |           |
| make check from dist tarball  |      |      |              |           |
| make rpm from dist tarball    |      | PASS |              |           |
| service kimchid start         |      | PASS |              |           |
|       **PAM Authentication**      |
| Authenticate as admin                |      | PASS |              |           |
| Authenticate as user                 |      | PASS |              |           |
| Authenticate with invalid user/pwd   |      | PASS |              |           |
| Change language at login             |      | PASS |              |           |
| Logout                               |      | PASS |              |           |
|      **LDAP Authentication**      |
| Authenticate as admin                |      |      |              |           |
| Authenticate as user                 |      |      |              |           |
| Authenticate with invalid user/pwd   |      |      |              |           |
| Change language at login             |      |      |              |           |
| Logout                               |      |      |              |           |
|       **Peers**         |
| Discover Kimchi peers         |      |      |              |           |
|      **Host Tab**       |
| Host information              |      | PASS |              |           |
| CPU Usage display             |      | PASS |              |           |
| Memory Usage display          |      | PASS |              |           |
| Network bandwidth display     |      | PASS |              |           |
| Disk bandwidth display        |      | PASS |              |           |
| Reboot / Shutdown             |      | PASS |              |           |
| Software Update               |      |      |              |           |
|     **Debug Reports**    |
| Create debug report           |      | PASS |              | (disabled) |
| Rename debug report           |      | PASS |              | (disabled) |
| Delete debug report           |      | PASS |              | (disabled) |
| Download debug report         |      | PASS |              | (disabled) |
|     **Repository Management**     |
| Add new repository            |      | PASS |              | (disabled) |             
| Edit repository               |      | PASS |              | (disabled) |
| Enable/Disable repository     |      | PASS |              | (disabled) |
| Delete repository             |      | PASS |              | (disabled) |
|       **Network Tab**       |
| Create new bridged network      |      | PASS |              |           |
| Create new bridged VLAN network |      |      |              |           |
| Create new isolated network     |      | PASS |              |           |
| Create new NAT network          |      | PASS |              |           |
| Deactivate/Activate network     |      | PASS |              |           |
| Delete network                  |      | PASS |              |           |
|       **Storage Tab**      |
| Deactivate/Activate pool      |            |            |            |            |
| View volumes for a pool       |            |            |            |            |
| Create a new dir pool         |            |            |            |            |
| Create a new NFS pool         |            |            |            |            |
| Create a new logical pool     |            |            |            |            |
| Extend a logical pool         |            |            |            |            |
| Create a new iSCSI pool       |            |            |            |            |
| Create a new SCSI FC pool     |            |            |            |            |
| Download file to a pool       |            |            |            |            |
| Upload file to a pool         | (disabled) | (disabled) | (disabled) | (disabled) |
| Delete a pool                 |            |            |            |            |
|       **Templates Tab**        |
| New template from local ISO   |            |      |              |           |
| New template from local img   |            |      |              |           |
| New template from remote URL  | (disabled) |      |              |           |
| Shallow scan choose file      |            |      |              |           |
| Shallow scan choose link      |            |      |              |           |
| Deep scan                     |            |      |              |           |
| Update template (all fields)  |            |      |              |           |
| Delete template               |            |      |              |           |
| Clone template                |            |      |              |           |
|       **Guests Tab**       |
| Create VM based on local ISO       |      |      |              |           |
| Create VM based on local img       |      |      |              |           |
| Create VM based on remote ISO      | ---- |      |              |           |
| Start VM                           |      |      |              |           |
| Stop VM                            |      |      |              |           |
| Delete VM                          |      |      |              |           |
| Restart VM                         |      |      |              |           |
| Clone VM                           |      |      |              |           |
| Screenshot                         |      |      |              |           |
| VNC / Spice                        |      |      |              |           |
| CPU Usage display                  |      |      |              |           |
| Network bandwidth display          |      |      |              |           |
| Disk bandwidth display             |      |      |              |           |
| Edit running VM (all fields)       |      |      |              |           |
| Edit powered off VM (all fields)   |      |      |              |           |
| Manage VM storages                 |      |      |              |           |
| Hot plug VM storages               |      |      |              |           |
| Manage VM PCI passthrough storages |      |      |              |           |
| Manage VM networks                 |      |      |              |           |
| Manage VM permissions on PAM       |      |      |              |           |
| Manage VM permissions on LDAP      |      |      |              |           |
| Manage VM snapshots                |      |      |              |           |
