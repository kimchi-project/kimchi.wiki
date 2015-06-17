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

1.5 Release Text Matrix
=======================
Please, make sure to test on different browsers and also on mobile ones    

| Item                          | RHEL 7.1 | Fedora 22 | Ubuntu 15.04 | openSUSE 13.2 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
|         **Build/Install**         |
| autogen                       | PASS | PASS | PASS | |
| make                          | PASS | PASS | PASS | |
| make check                    | [#450](https://github.com/kimchi-project/kimchi/issues/450) | [#450](https://github.com/kimchi-project/kimchi/issues/450), [#655](https://github.com/kimchi-project/kimchi/issues/655), [#656](https://github.com/kimchi-project/kimchi/issues/656) | [#656](https://github.com/kimchi-project/kimchi/issues/656) | |
| make rpm / make deb           | [#653](https://github.com/kimchi-project/kimchi/issues/653) |[#653](https://github.com/kimchi-project/kimchi/issues/653) | PASS | |
| rpm / deb install             | PASS | | PASS | |
| rpm / deb uninstall           | PASS | | PASS | |
| autogen from dist tarball     | | PASS | | |
| make from dist tarball        | | PASS | | |
| make check from dist tarball  | | [#450](https://github.com/kimchi-project/kimchi/issues/450), [#655](https://github.com/kimchi-project/kimchi/issues/655), [#656](https://github.com/kimchi-project/kimchi/issues/656) | | |
| make rpm from dist tarball    | | [#653](https://github.com/kimchi-project/kimchi/issues/653) | | |
| service kimchid start         | PASS | | PASS | |
|       **PAM Authentication**      |
| Authenticate as admin                | PASS | PASS | PASS | |
| Authenticate as user                 | | PASS | PASS | |
| Authenticate with invalid user/pwd   | PASS | PASS | PASS | |
| Change language at login             | FAIL | PASS | PASS | |
| Logout                               | PASS | PASS | PASS | |
|      **LDAP Authentication**      |
| Authenticate as admin                | | PASS | | |
| Authenticate as user                 | | PASS | | |
| Authenticate with invalid user/pwd   | | PASS | | |
| Change language at login             | | PASS | | |
| Logout                               | | PASS | | |
|       **Peers**         |
| Discover Kimchi peers         | | | | |
|      **Host Tab**       |
| Host information              | PASS | PASS | PASS | |
| CPU Usage display             | PASS | PASS | PASS | |
| Memory Usage display          | PASS | PASS | PASS | |
| Network bandwidth display     | PASS | PASS | PASS | |
| Disk bandwidth display        | PASS | PASS | PASS | |
| Reboot / Shutdown             | PASS | PASS |  | |
| Software Update               |[#657](https://github.com/kimchi-project/kimchi/issues/657) | [#618](https://github.com/kimchi-project/kimchi/issues/618), [#662](https://github.com/kimchi-project/kimchi/issues/662), [#663](https://github.com/kimchi-project/kimchi/issues/663) | | |
|     **Debug Reports**    |
| Create debug report           | PASS | [#511](https://github.com/kimchi-project/kimchi/issues/511) | PASS | (disabled) |
| Rename debug report           | PASS | | PASS | (disabled) |
| Delete debug report           | PASS | | PASS | (disabled) |
| Download debug report         | PASS | | PASS | (disabled) |
|     **Repository Management**     |
| Add new repository            | [#657](https://github.com/kimchi-project/kimchi/issues/657) | [#461](https://github.com/kimchi-project/kimchi/issues/461) | | (disabled) |
| Edit repository               |[#657](https://github.com/kimchi-project/kimchi/issues/657) | [#461](https://github.com/kimchi-project/kimchi/issues/461) | | (disabled) |
| Enable/Disable repository     | [#657](https://github.com/kimchi-project/kimchi/issues/657) | PASS | | (disabled) |
| Delete repository             | [#657](https://github.com/kimchi-project/kimchi/issues/657) | PASS | | (disabled) |
|       **Network Tab**       |
| Create new bridged network      | PASS | PASS | PASS | |
| Create new bridged VLAN network | PASS | [#650](https://github.com/kimchi-project/kimchi/issues/650) | | |
| Create new isolated network     | PASS | PASS | PASS | |
| Create new NAT network          | PASS | PASS | PASS | |
| Deactivate/Activate network     | PASS | PASS | PASS | |
| Delete network                  | PASS | PASS | PASS | |
|       **Storage Tab**      |
| Deactivate/Activate pool      | PASS | | PASS | |
| View volumes for a pool       | PASS | | PASS | |
| Create a new dir pool         | PASS | | PASS | |
| Create a new NFS pool         | | | | |
| Create a new logical pool     | | | | |
| Extend a logical pool         | | | | |
| Create a new iSCSI pool       | | | | |
| Create a new SCSI FC pool     | | | | |
| Download file to a pool       | PASS | | PASS | |
| Upload file to a pool         | PASS | | PASS | |
| Delete a pool                 | PASS | | PASS | |
|       **Templates Tab**        |
| New template from local ISO   | PASS | | PASS | |
| New template from local img   | PASS | | | |
| New template from remote URL  | (disabled) | | PASS | |
| Shallow scan choose file      | | | | |
| Shallow scan choose link      | | | | |
| Deep scan                     | PASS | | | |
| Update template (all fields)  | PASS | | | |
| Delete template               | PASS | | PASS | |
| Clone template                | PASS | | PASS | |
|       **Guests Tab**       |
| Create VM based on local ISO       | PASS | | PASS | |
| Create VM based on local img       | PASS | | | |
| Create VM based on remote ISO      |(disabled) | | PASS | |
| Start VM                           | PASS | | PASS | |
| Stop VM                            | PASS | | PASS | |
| Delete VM                          | PASS | | PASS | |
| Restart VM                         | PASS | | PASS | |
| Pause VM                           | PASS | | PASS | |
| Resume VM                          | PASS | | PASS | |
| Clone VM                           | [#658](https://github.com/kimchi-project/kimchi/issues/658) | | PASS | |
| Screenshot                         | PASS | | PASS | |
| VNC / Spice                        | PASS | | PASS | |
| CPU Usage display                  | PASS | | PASS | |
| Network bandwidth display          | PASS | | PASS | |
| Disk bandwidth display             | PASS | | PASS | |
| Edit running VM (all fields)       | PASS | | | |
| Edit powered off VM (all fields)   | PASS | | | |
| Manage VM storages                 | PASS | | | |
| Hot plug VM storages               | | | | |
| Hot plug VM network interfaces     | | | | |
| Edit network MAC address           | PASS | | | |
| Manage VM PCI passthrough storages | | | | |
| Manage VM networks                 | PASS | | | |
| Manage VM permissions on PAM       | PASS | | | |
| Manage VM permissions on LDAP      | | | | |
| Manage VM snapshots                | PASS | | | |