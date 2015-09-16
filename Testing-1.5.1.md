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

1.5.1 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | RHEL 7.1 | Fedora 22 | Ubuntu 15.04 | openSUSE 13.2 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
|         **Build/Install**         |
| autogen                       |      |      |              |           |
| make                          |      |      |              |           |
| make check                    |      |      |              |           |     
| make rpm / make deb           |      |      |              |           |
| rpm / deb install             |      |      |              |           |
| rpm / deb uninstall           |      |      |              |           |
| autogen from dist tarball     |      |      |              |           |
| make from dist tarball        |      |      |              |           |
| make check from dist tarball  |      |      |              |           |
| make rpm from dist tarball    |      |      |              |           |
| service kimchid start         |      |      |              |           |
|       **PAM Authentication**      |
| Authenticate as admin                |      |      |              |           |
| Authenticate as user                 |      |      |              |           |
| Authenticate with invalid user/pwd   |      |      |              |           |
| Change language at login             |      |      |              |           |
| Logout                               |      |      |              |           |
|      **LDAP Authentication**      |
| Authenticate as admin                |      |      |              |           |
| Authenticate as user                 |      |      |              |           |
| Authenticate with invalid user/pwd   |      |      |              |           |
| Change language at login             |      |      |              |           |
| Logout                               |      |      |              |           |
|       **Peers**         |
| Discover Kimchi peers         |      |      |              |           |
|      **Host Tab**       |
| Host information              |      |      |              |           |
| CPU Usage display             |      |      |              |           |
| Memory Usage display          |      |      |              |           |
| Network bandwidth display     |      |      |              |           |
| Disk bandwidth display        |      |      |              |           |
| Reboot / Shutdown             |      |      |              |           |
| Software Update               |      |      |              |           |
|     **Debug Reports**    |
| Create debug report           |      |      |              | (disabled) |
| Rename debug report           |      |      |              | (disabled) |
| Delete debug report           |      |      |              | (disabled) |
| Download debug report         |      |      |              | (disabled) |
|     **Repository Management**     |
| Add new repository            |      |      |              | (disabled) |             
| Edit repository               |      |      |              | (disabled) |
| Enable/Disable repository     |      |      |              | (disabled) |
| Delete repository             |      |      |              | (disabled) |
|       **Network Tab**       |
| Create new bridged network      |      |      |              |           |
| Create new bridged VLAN network |      |      |              |           |
| Create new isolated network     |      |      |              |           |
| Create new NAT network          |      |      |              |           |
| Deactivate/Activate network     |      |      |              |           |
| Delete network                  |      |      |              |           |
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
