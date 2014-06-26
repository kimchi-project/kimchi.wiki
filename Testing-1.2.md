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
Back-end Matrix

| Item                          | RHEL 6.5 | Fedora 20 | Ubuntu 13.10 | openSUSE 13.1 | 
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
| **Build/Install**                                                                   |
| autogen                       |  PASS    |       |   PASS       |           |
| make                          |  PASS    |       |   PASS       |           |
| make check                    |  PASS    |       |   lack of pep8, [issue346](https://github.com/kimchi-project/kimchi/issues/346)      |           |
| make rpm / make deb           |      |       |  PASS        |           |
| rpm / deb install             |      |       |    FAIL      |           |
| autogen from dist tarball     |      |       |          |           |
| make from dist tarball        |      |       |          |           |
| make check from dist tarball  |      |       |          |           |
| make rpm from dist tarball    |      |       |          |           |
| service kimchid start         |      |       |   PASS       |           |
| **Authentication** |
| Authenticate over HTTP        |    |       |     PASS     |           |
| Authenticate over HTTPS       |    |       |     PASS     |           |
| Authenticate as root          |    |       |   PASS       |           |
| Authenticate as non-root      |    |       |     PASS     |           |
| Change language at login      |    |       |    PASS      |           |
| Logout                        |    |       |    PASS      |           |
| **Host Tab** |
| Host information              |    |       |      PASS    |           |
| CPU Usage display             |    |       |          PASS|           |
| Memory Usage display          |    |       |          PASS|           |
| Network bandwidth display     |    |       |          PASS|           |
| Disk bandwidth display        |    |       |          PASS|           |
| Reboot / Shutdown             |    |       |       PASS   |         |
| Debug Reports                 |    |       |          PASS|(disabled) |
| Software Update               |    |       |          BUG|           |
| Repository Management         |    |       |          |(disabled) |
| **Guests Tab** |
| Create VM                     |    |       |          PASS|           |
| Start VM                      |    |       |          PASS|           |
| Stop VM                       |    |       |          PASS|           |
| Delete VM                     |    |       |          PASS|           |
| Restart VM                    |    |       |          PASS|           |
| Edit VM                       |    |       |     PASS     |           |
| Manage CDROM                  |    |       |          BUG|           |
| Screenshot                    |    |       |          PASS|           |
| VNC                           |    |       |          |           |
| CPU Usage display             |    |       |          PASS|           |
| Network bandwidth display     |    |       |          PASS|           |
| Disk bandwidth display        |    |       |          PASS|           |
| **Templates Tab**|
| New template from local path  |    |       |          |           |
| New template from remote URL  | (disabled)|    |          |     |
| Shallow scan choose file      |    |       |      PASS    |           |
| Shallow scan choose link      |        |       |              |               |
| Deep scan                     |    |       |      PASS        |           |
| Update template (all fields)  |        |       |    PASS      |               |
| Delete template               |    |       |       PASS   |           |
| **Storage Tab** |
| Deactivate/Activate pool      |      |       |   PASS       |           |
| View volumes for a pool       |      |       |      PASS    |           |
| Create a new dir pool         |      |       |         PASS |           |
| Create a new nfs pool         |          |           |     PASS         |               |
| Create a new logical pool     |          |           |         PASS     |               |
| Create a new iSCSI pool     |          |           |   PASS           |               |
| Delete a pool                 |      |       |   bug       |           |
| **Network Tab** |
| Create new bridged network      |      |       |          |           |
| Create new bridged VLAN network |      |       |          |           |
| Create new isolated network     |      |       |          |           |
| Create new NAT network          |      |       |          |           |
| Deactivate/Activate network     |      |       |          |           |
| Delete network                  |      |       |          |           |

Front-end Matrix
* Kimchi runs on Fedora 18 for Safari & Chrome testing

| Item                          |   IE9+   | Firefox(&ESR) |    Safari    |    Chrome    | 
| ----------------------------- |:--------:|:-------------:|:------------:|:------------:|
| **Authentication**                                                                     |
| Authenticate over HTTP        |          |               |              |              |
| Authenticate over HTTPS       |          |       |          |           |
| Authenticate as root          |          |       |          |           |
| Authenticate as non-root      |          |       |          |           |
| Change language at login      |          |       |          |           |
| Logout                        |          |       |          |           |
| **Host Tab** |
| Host information              |          |       |          |           |
| CPU Usage display             |          |       |          |           |
| Memory Usage display          |          |       |          |           |
| Network bandwidth display     |          |       |          |           |
| Disk bandwidth display        |          |       |          |           |
| Reboot / Shutdown             |          |       |          |           |
| Debug Reports                 |          |       |          |(disabled) |
| Software Update               |          |       |          |           |
| Repository Management         |          |       |          |(disabled) |
| **Guests Tab** |
| Create VM                     |          |       |          |           |
| Start VM                      |          |       |          |           |
| Stop VM                       |          |       |          |           |
| Delete VM                     |          |       |          |           |
| Restart VM                    |          |       |          |           |
| Edit VM                       |          |       |          |           |
| Manage CDROM                  |          |       |          |           |
| Screenshot                    |          |       |          |           |
| VNC                           |          |       |          |           |
| CPU Usage display             |          |       |          |           |
| Network bandwidth display     |          |       |          |           |
| Disk bandwidth display        |          |       |          |           |
| **Templates Tab**|
| New template from local path  |          |       |          |           |
| New template from remote URL  |(disabled)|    |          |     |
| Shallow scan choose file      |          |       |          |           |
| Shallow scan choose link      |              |       |              |               |
| Deep scan                     |          |       |              |           |
| Update template (all fields)  |              |       |          |               |
| Delete template               |          |       |          |           |
| **Storage Tab** |
| Deactivate/Activate pool      |          |       |          |           |
| View volumes for a pool       |          |       |          |           |
| Create a new dir pool         |          |       |          |           |
| Create a new nfs pool         |          |           |              |               |
| Create a new logical pool     |          |           |              |               |
| Create a new iSCSI pool       |          |           |              |               |
| Delete a pool                 |          |       |          |           |
| **Network Tab** |
| Create new bridged network      |        |       |          |           |
| Create new bridged VLAN network |        |       |          |           |
| Create new isolated network     |        |       |          |           |
| Create new NAT network          |        |       |          |           |
| Deactivate/Activate network     |        |       |          |           |
| Delete network                  |        |       |          |           |