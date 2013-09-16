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


| Item                          | RHEL 6.4 | Fedora 19 | Ubuntu 13.04 | openSUSE 12.3 |
| ----------------------------- |:--------:|:---------:|:------------:|:-------------:|
| **Build/Install**                                                                   |
| make                          | OK |
| make check                    | #133 |
| make rpm / make deb           | #138 |
| rpm / deb install             |
| make rpm from dist tarball    |
| service kimchid start         | 
| **Authentication** |
| Authenticate over HTTP        | OK |
| Authenticate over HTTPS       | OK |
| Authenticate as root          |
| Change language at login      | #26 |
| **VM Templates**|
| New template from local path  | OK |
| Shallow scan choose file      | OK |
| Shallow scan choose link      | OK |
| Update template name          |
| Delete template               | OK |
| **VM lifecycle** |
| Create VM                     | #24 |
| Start VM                      | OK |
| Stop VM                       | OK |
| Delete VM                     | OK |
| Screenshot                    | #134 |
| VNC                           |
| CPU Usage display             | OK |
| Network bandwidth display     | #139 |
| Storage bandwidth display     | #140 |
| **Storage UI** |
| Deactivate/Activate 'default' pool |
| View volumes for a pool       |
| Create a new pool             |
| Delete a pool                 |