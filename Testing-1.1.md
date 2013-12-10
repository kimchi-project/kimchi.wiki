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
| Authenticate over HTTP        |        |           |              |               |      PASS        |
| Authenticate over HTTPS       |        |           |              |               |      PASS         |
| Authenticate as root          |        |           |              |               |      PASS         |
| Change language at login      |        |           |              |               |      PASS         |
| Logout                        |        |           |              |               |    [issue248](https://github.com/kimchi-project/kimchi/issues/248)           |
| **Host Tab** |
| Host information              |        |           |              |               |   PASS            |
| CPU Usage display             |        |           |              |               |    PASS           |
| Memory Usage display          |        |           |              |               |    PASS           |
| Network bandwidth display     |        |           |              |               |    PASS           |
| Disk bandwidth display        |        |           |              |               |    PASS           |
| Reboot / Shutdown             |        |           |              |               |               |
| Debug Reports                 |        |           |              | (disabled)    |   [issue256](https://github.com/kimchi-project/kimchi/issues/256) [issue257](https://github.com/kimchi-project/kimchi/issues/257)           |
| **Guests Tab** |
| Create VM                     |        |           |              |               |    [issue261](https://github.com/kimchi-project/kimchi/issues/261)           |
| Start VM                      |        |           |              |               |     PASS          |
| Stop VM                       |        |           |              |               |     PASS          |
| Delete VM                     |        |           |              |               |     PASS          |
| Restart VM                    |        |           |              |               |     PASS          |
| Edit VM                       |        |           |              |               |     PASS          |
| Screenshot                    |        |           |              |               |      PASS         |
| VNC                           |        |           |              |               |       [issue239](https://github.com/kimchi-project/kimchi/issues/239)        |
| CPU Usage display             |        |           |              |               |     [issue254](https://github.com/kimchi-project/kimchi/issues/254)          |
| Network bandwidth display     |        |           |              |               |      PASS         |
| Disk bandwidth display        |        |           |              |               |      [issue258](https://github.com/kimchi-project/kimchi/issues/258)         |
| **Templates Tab**|
| New template from local path  |        |           |              |               |    PASS           |
| New template from remote URL  | (disabled)|        |              |               |    PASS            |
| Shallow scan choose file      |        |           |              |               |   PASS            |
| Shallow scan choose link      |        |           |              |               |               |
| Deep scan                     |        |           |              |               |   [issue253](https://github.com/kimchi-project/kimchi/issues/253)            |
| Update template (all fields)  |        |           |              |               |      [issue252](https://github.com/kimchi-project/kimchi/issues/252)         |
| Delete template               |        |           |              |               |     PASS          |
| **Storage Tab** |
| Deactivate/Activate pool      |          |           |              |               |     PASS          |
| View volumes for a pool       |          |           |              |               |   [issue260](https://github.com/kimchi-project/kimchi/issues/260)            |
| Create a new dir pool         |          |           |              |               |    PASS           |
| Create a new nfs pool         |          |           |              |               |    PASS           |
| Delete a pool                 |          |           |              |               |     PASS          |
| **Network Tab** |
| Create new bridged network      |          |           |              |               |    PASS           |
| Create new isolated network     |          |           |              |               |               |
| Create new NAT network          |          |           |              |               |               |
| Deactivate/Activate network     |          |           |              |               |               |
| Delete network                  |          |           |              |               |               |