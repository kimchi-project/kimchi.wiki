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
| make                          | OK       | OK        |              |               |
| make check                    | #133     | #148      |              |               |
| make rpm / make deb           | #138     | OK        |              |               |
| rpm / deb install             |          | OK        |              |               |
| make rpm from dist tarball    |          | OK        |              |               |
| service kimchid start         |          | OK        |              |               | | 
| **Authentication** |
| Authenticate over HTTP        | OK       | OK        |              |               |
| Authenticate over HTTPS       | OK       | OK        |              |               |
| Authenticate as root          |          | OK        |              |               |
| Change language at login      | #26      | #26       |              |               | 
| **VM Templates**|
| New template from local path  | OK       | OK        |              |               |
| Shallow scan choose file      | OK       | OK        |              |               |
| Shallow scan choose link      | OK       | #149      |              |               |
| Update template name          |          | OK        |              |               |
| Delete template               | OK       | OK        |              |               |
| **VM lifecycle** |
| Create VM                     | #24      | OK        |              |               |
| Start VM                      | OK       | OK        |              |               |
| Stop VM                       | OK       | OK        |              |               |
| Delete VM                     | OK       | OK        |              |               |
| Screenshot                    | #134     | OK        |              |               |
| VNC                           |          | OK        |              |               |
| CPU Usage display             | OK       | OK        |              |               |
| Network bandwidth display     | #139     | OK        |              |               |
| Storage bandwidth display     | #140     | OK        |              |               |
| **Storage UI** |
| Deactivate/Activate 'default' pool |     | OK        |              |               |
| View volumes for a pool       |          | OK        |              |               |
| Create a new pool             |          | OK        |              |               |
| Delete a pool                 |          | OK        |              |               |