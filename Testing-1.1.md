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
| autogen                       |  PASS    |  PASS     |      PASS    |      PASS     |     PASS      |
| make                          |  PASS    |  PASS     |      PASS    |      PASS     |     PASS      |
| make check                    |  PASS    |  PASS     |     PASS     |               |     [issue 247](https://github.com/kimchi-project/kimchi/issues/247 )|
| make rpm / make deb           |  PASS    |  PASS     |              |               |               |
| rpm / deb install             |  PASS    |  PASS     |              |               |               |
| autogen from dist tarball     |  PASS    |  PASS     |              |               |               |
| make from dist tarball        |  PASS    |  PASS     |              |               |               |
| make check from dist tarball  |  [issue 278](https://github.com/kimchi-project/kimchi/issues/278)    |  PASS     |              |               |               |
| make rpm from dist tarball    |          |  PASS     |              |               |               |
| service kimchid start         |  [issue 274](https://github.com/kimchi-project/kimchi/issues/274)    |  PASS     |              |               |               |
| **Authentication** |
| Authenticate over HTTP        |  PASS  |  PASS     |     PASS     |     PASS      |      PASS        |
| Authenticate over HTTPS       |  PASS  |  PASS     |     PASS     |     PASS      |      PASS         |
| Authenticate as root          |  PASS  |  PASS     |     ----     |     PASS      |      PASS         |
| Change language at login      |        |  PASS     |     PASS     |               |      PASS         |
| Logout                        |  PASS  |  PASS     |     PASS     |               |    PASS          |
| **Host Tab** |
| Host information              |  PASS  |  PASS     |     PASS     |     PASS      |   PASS            |
| CPU Usage display             |  PASS  |  PASS     |     PASS     |     PASS      |    PASS           |
| Memory Usage display          |  PASS  |  PASS     |     PASS     |     PASS      |    PASS           |
| Network bandwidth display     |  PASS  |  PASS     |     PASS     |     PASS      |    PASS           |
| Disk bandwidth display        |  PASS  |  PASS     |     PASS     |     PASS      |    PASS           |
| Reboot / Shutdown             |  PASS  |  PASS     |     PASS     |     PASS      |               |
| Debug Reports                 |  PASS  |  PASS     |     PASS     | (disabled)    |   [issue256](https://github.com/kimchi-project/kimchi/issues/256) [issue257](https://github.com/kimchi-project/kimchi/issues/257)           |
| **Guests Tab** |
| Create VM                     |        |  PASS     |              |               |    [issue261](https://github.com/kimchi-project/kimchi/issues/261)           |
| Start VM                      |  PASS  |  PASS     |    PASS      |     PASS      |     PASS          |
| Stop VM                       |  PASS  |  PASS     |    PASS      |     PASS      |     PASS          |
| Delete VM                     |  PASS  |  PASS     |    PASS      |     PASS      |     PASS          |
| Restart VM                    |        |  PASS     |    PASS      |     PASS      |     PASS          |
| Edit VM                       |  PASS  |  PASS     |    PASS      |     PASS      |     PASS          |
| Screenshot                    |  PASS  |  PASS     |              |     PASS      |      PASS         |
| VNC                           |  PASS  |  PASS     |     PASS     |     PASS      |       [issue239](https://github.com/kimchi-project/kimchi/issues/239)        |
| CPU Usage display             |  PASS  |  PASS     |     PASS     |     PASS      |     [issue254](https://github.com/kimchi-project/kimchi/issues/254)          |
| Network bandwidth display     |  PASS  |  PASS     |       PASS   |     PASS      |      PASS         |
| Disk bandwidth display        |  PASS  |  PASS     |       PASS   |     PASS      |      [issue258](https://github.com/kimchi-project/kimchi/issues/258)         |
| **Templates Tab**|
| New template from local path  |  PASS  |  PASS     |     PASS     |      PASS     |    PASS           |
| New template from remote URL  | (disabled)|  PASS  |              |    (disabled) |    PASS            |
| Shallow scan choose file      |  PASS  |  PASS     |     PASS     |               |   PASS            |
| Shallow scan choose link      |        |  PASS     |              |               |               |
| Deep scan                     |  PASS  |  PASS     |              |               |   PASS            |
| Update template (all fields)  |        |  PASS     |              |               |      [issue252](https://github.com/kimchi-project/kimchi/issues/252)         |
| Delete template               |  PASS  |  PASS     |     PASS     |      PASS     |     PASS          |
| **Storage Tab** |
| Deactivate/Activate pool      |  PASS    |  PASS     |    PASS      |     PASS      |     PASS          |
| View volumes for a pool       |  PASS    |  PASS     |    PASS      |     PASS      |   [issue260](https://github.com/kimchi-project/kimchi/issues/260)            |
| Create a new dir pool         |  PASS    |  PASS     |     PASS     |     PASS      |    PASS           |
| Create a new nfs pool         |          |           |              |               |    PASS           |
| Create a new logical pool         |          |           |              |               |    PASS           |
| Delete a pool                 |   PASS   |  PASS     |              |      PASS     |     PASS          |
| **Network Tab** |
| Create new bridged network      |  [issues 271](https://github.com/kimchi-project/kimchi/issues/271)        |  PASS     |              |     PASS      |    PASS           |
| Create new isolated network     |  PASS    |  PASS     |              |     PASS      |               |
| Create new NAT network          |  PASS    |  PASS     |              |     PASS      |               |
| Deactivate/Activate network     |  PASS    |  PASS     |              |     PASS      |               |
| Delete network                  |  PASS    |  PASS     |              |     PASS      |               |