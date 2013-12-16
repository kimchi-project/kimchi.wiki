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
| autogen                       |  PASS    |           |      PASS    |      PASS     |     PASS      |
| make                          |  PASS    |           |      PASS    |      PASS     |     PASS      |
| make check                    |  [issue 273](https://github.com/kimchi-project/kimchi/issues/273)        |           |     PASS     |               |     [issue 247](https://github.com/kimchi-project/kimchi/issues/247 )|
| make rpm / make deb           |  PASS    |           |              |               |               |
| rpm / deb install             |  PASS    |           |              |               |               |
| autogen from dist tarball     |  PASS    |           |              |               |               |
| make from dist tarball        |  PASS    |           |              |               |               |
| make check from dist tarball  |  [issue 278](https://github.com/kimchi-project/kimchi/issues/278)    |           |              |               |               |
| make rpm from dist tarball    |          |           |              |               |               |
| service kimchid start         |  [issue 274](https://github.com/kimchi-project/kimchi/issues/274)    |           |              |               |               |
| **Authentication** |
| Authenticate over HTTP        |        |           |     PASS     |     PASS      |      PASS        |
| Authenticate over HTTPS       |        |           |     PASS     |     PASS      |      PASS         |
| Authenticate as root          |        |           |     ----     |     PASS      |      PASS         |
| Change language at login      |        |           |     PASS     |               |      PASS         |
| Logout                        |        |           |     PASS     |               |    PASS          |
| **Host Tab** |[issues 272](https://github.com/kimchi-project/kimchi/issues/272)
| Host information              |   ^    |           |     PASS     |     PASS      |   PASS            |
| CPU Usage display             |   ^    |           |     PASS     |     PASS      |    PASS           |
| Memory Usage display          |   ^    |           |     PASS     |     PASS      |    PASS           |
| Network bandwidth display     |   ^    |           |     PASS     |     PASS      |    PASS           |
| Disk bandwidth display        |   ^    |           |     PASS     |     PASS      |    PASS           |
| Reboot / Shutdown             |   ^    |           |     PASS     |               |               |
| Debug Reports                 |   ^    |           |     PASS     | (disabled)    |   [issue256](https://github.com/kimchi-project/kimchi/issues/256) [issue257](https://github.com/kimchi-project/kimchi/issues/257)           |
| **Guests Tab** |
| Create VM                     |        |           |              |               |    [issue261](https://github.com/kimchi-project/kimchi/issues/261)           |
| Start VM                      |        |           |    PASS      |     PASS      |     PASS          |
| Stop VM                       |        |           |    PASS      |     PASS      |     PASS          |
| Delete VM                     |        |           |    PASS      |     PASS      |     PASS          |
| Restart VM                    |        |           |    PASS      |     PASS      |     PASS          |
| Edit VM                       |        |           |    PASS      |     PASS      |     PASS          |
| Screenshot                    |        |           |              |     PASS      |      PASS         |
| VNC                           |        |           |     PASS     |     PASS      |       [issue239](https://github.com/kimchi-project/kimchi/issues/239)        |
| CPU Usage display             |        |           |     PASS     |     PASS      |     [issue254](https://github.com/kimchi-project/kimchi/issues/254)          |
| Network bandwidth display     |        |           |       PASS   |     PASS      |      PASS         |
| Disk bandwidth display        |        |           |       PASS   |     PASS      |      [issue258](https://github.com/kimchi-project/kimchi/issues/258)         |
| **Templates Tab**|
| New template from local path  |        |           |     PASS     |      PASS     |    PASS           |
| New template from remote URL  | (disabled)|        |              |               |    PASS            |
| Shallow scan choose file      |        |           |     PASS     |               |   PASS            |
| Shallow scan choose link      |        |           |              |               |               |
| Deep scan                     |        |           |              |               |   PASS            |
| Update template (all fields)  |        |           |              |               |      [issue252](https://github.com/kimchi-project/kimchi/issues/252)         |
| Delete template               |        |           |     PASS     |      PASS     |     PASS          |
| **Storage Tab** |
| Deactivate/Activate pool      |          |           |    PASS      |     PASS      |     PASS          |
| View volumes for a pool       |          |           |    PASS      |     PASS      |   [issue260](https://github.com/kimchi-project/kimchi/issues/260)            |
| Create a new dir pool         |          |           |     PASS     |     PASS      |    PASS           |
| Create a new nfs pool         |          |           |              |               |    PASS           |
| Create a new logical pool         |          |           |              |               |    PASS           |
| Delete a pool                 |          |           |              |      PASS     |     PASS          |
| **Network Tab** |
| Create new bridged network      |  [issues 271](https://github.com/kimchi-project/kimchi/issues/271)        |           |              |     PASS      |    PASS           |
| Create new isolated network     |  PASS    |           |              |     PASS      |               |
| Create new NAT network          |  PASS    |           |              |     PASS      |               |
| Deactivate/Activate network     |  PASS    |           |              |     PASS      |               |
| Delete network                  |  PASS    |           |              |     PASS      |               |