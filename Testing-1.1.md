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

1.1 Release Text Matrix
=======================

Also verify Kimchi in different browsers: Fiferox, Chrome, IE, mobile browsers, etc.

| Item                          | RHEL 6.5 | Fedora 19 | Ubuntu 13.10 | openSUSE 13.1 | Ubuntu 13.04  |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|:-------------:|
| **Build/Install**                                                                                   |
| autogen                       |          |           |              |               |     PASS          |
| make                          |          |           |              |               |     PASS          |
| make check                    |          |           |              |               |     [issue 247](https://github.com/kimchi-project/kimchi/issues/247 )         |
| make rpm / make deb           |          |           |              |               |               |
| rpm / deb install             |          |           |              |               |               |
| autogen from dist tarball     |          |           |              |               |               |
| make from dist tarball        |          |           |              |               |               |
| make check from dist tarball  |          |           |              |               |               |
| make rpm from dist tarball    |          |           |              |               |               |
| service kimchid start         |          |           |              |               |               |
| **Authentication** |
| Authenticate over HTTP        |        |           |              |               |               |
| Authenticate over HTTPS       |        |           |              |               |               |
| Authenticate as root          |        |           |              |               |               |
| Change language at login      |        |           |              |               |               |
| Logout                        |        |           |              |               |    [issue248](https://github.com/kimchi-project/kimchi/issues/248)           |
| **Host Tab** |
| Host information              |        |           |              |               |               |
| CPU Usage display             |        |           |              |               |               |
| Memory Usage display          |        |           |              |               |               |
| Network bandwidth display     |        |           |              |               |               |
| Disk bandwidth display        |        |           |              |               |               |
| Reboot / Shutdown             |        |           |              |               |               |
| Debug Reports                 |        |           |              | (disabled)    |               |
| **Guests Tab** |
| Create VM                     |        |           |              |               |               |
| Start VM                      |        |           |              |               |               |
| Stop VM                       |        |           |              |               |               |
| Delete VM                     |        |           |              |               |               |
| Edit VM                       |        |           |              |               |               |
| Screenshot                    |        |           |              |               |               |
| VNC                           |        |           |              |               |               |
| CPU Usage display             |        |           |              |               |               |
| Network bandwidth display     |        |           |              |               |               |
| Disk bandwidth display        |        |           |              |               |               |
| **Templates Tab**|
| New template from local path  |        |           |              |               |               |
| New template from remote URL  | (disabled)|        |              |               |               |
| Shallow scan choose file      |        |           |              |               |               |
| Shallow scan choose link      |        |           |              |               |               |
| Deep scan                     |        |           |              |               |               |
| Update template (all fields)  |        |           |              |               |               |
| Delete template               |        |           |              |               |               |
| **Storage Tab** |
| Deactivate/Activate pool      |          |           |              |               |               |
| View volumes for a pool       |          |           |              |               |               |
| Create a new dir pool         |          |           |              |               |               |
| Create a new nfs pool         |          |           |              |               |               |
| Delete a pool                 |          |           |              |               |               |
| **Network Tab** |
| Create new bridged network      |          |           |              |               |               |
| Create new isolated network     |          |           |              |               |               |
| Create new NAT network          |          |           |              |               |               |
| Deactivate/Activate network     |          |           |              |               |               |
| Delete network                  |          |           |              |               |               |