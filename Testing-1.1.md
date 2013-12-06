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

1.0 Release Text Matrix
=======================


| Item                          | RHEL 6.4 | Fedora 19 | Ubuntu 13.10 | openSUSE 13.1 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
| **Build/Install**                                                                   |
| autogen                       |          |           |              |               |
| make                          |          |           |              |               |
| make check                    |          |           |              |               |
| make rpm / make deb           |          |           |              |               |
| rpm / deb install             |          |           |              |               |
| autogen from dist tarball     |          |           |              |               |
| make from dist tarball        |          |           |              |               |
| make check from dist tarball  |          |           |              |               |
| make rpm from dist tarball    |          |           |              |               |
| service kimchid start         |          |           |              |               |
| **Authentication** |
| Authenticate over HTTP        |        |           |              |               |
| Authenticate over HTTPS       |        |           |              |               |
| Authenticate as root          |        |           |              |               |
| Change language at login      |        |           |              |               | 
| **VM Templates**|
| New template from local path  |        |           |              |               |
| New template from remote URL  | (not supported)       |           |              |               |
| Shallow scan choose file      |        |           |              |               |
| Shallow scan choose link      |        |           |              |               |
| Deep scan                     |        |           |              |               |
| Update template (all fields)  |        |           |              |               |
| Delete template               |        |           |              |               |
| **VM lifecycle** |
| Create VM                     |        |           |              |               |
| Start VM                      |        |           |              |               |
| Stop VM                       |        |           |              |               |
| Delete VM                     |        |           |              |               |
| Edit VM                       |        |           |              |               |
| Screenshot                    |        |           |              |               |
| VNC                           |        |           |              |               |
| CPU Usage display             |        |           |              |               |
| Network bandwidth display     |        |           |              |               |
| Storage bandwidth display     |        |           |              |               |
| **Storage UI** |
| Deactivate/Activate pool |     |           |              |               |
| View volumes for a pool       |          |           |              |               |
| Create a new dir pool             |          |           |              |               |
| Create a new nfs pool             |          |           |              |               |
| Delete a pool                 |          |           |              |               |