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
| make                          | OK       | OK        | OK           |               |
| make check                    | #133     | #148      |              |               |
| make rpm / make deb           | #138     | OK        | OK           |               |
| rpm / deb install             |          | OK        | OK           |               |
| make rpm from dist tarball    |          | OK        | OK           |               |
| service kimchid start         |          | OK        | OK           |               | | 
| **Authentication** |
| Authenticate over HTTP        | OK       | OK        | OK           |               |
| Authenticate over HTTPS       | OK       | OK        | OK           |               |
| Authenticate as root          |          | OK        |(Not enabled) |               |
| Change language at login      | #26      | #26       | #26          |               | 
| **VM Templates**|
| New template from local path  | OK       | OK        | OK           |               |
| Shallow scan choose file      | OK       | OK        | OK           |               |
| Shallow scan choose link      | OK       | #149      | #149         |               |
| Update template name          |          | OK        | OK           |               |
| Delete template               | OK       | OK        | OK           |               |
| **VM lifecycle** |
| Create VM                     | #24      | OK        | OK           |               |
| Start VM                      | OK       | OK        | #24          |               |
| Stop VM                       | OK       | OK        | OK           |               |
| Delete VM                     | OK       | #150      | #150         |               |
| Screenshot                    | #134     | OK        | OK           |               |
| VNC                           |          | OK        | OK           |               |
| CPU Usage display             | OK       | OK        | OK           |               |
| Network bandwidth display     | #139     | OK        | OK           |               |
| Storage bandwidth display     | #140     | OK        | OK           |               |
| **Storage UI** |
| Deactivate/Activate 'default' pool |     | OK        | OK           |               |
| View volumes for a pool       |          | OK        | OK           |               |
| Create a new pool             |          | OK        | OK           |               |
| Delete a pool                 |          | OK        | OK           |               |