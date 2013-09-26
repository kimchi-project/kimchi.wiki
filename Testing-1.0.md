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
| make                          | OK       | OK        | OK           | OK            |
| make check                    | #172     | #148      |              |               |
| make rpm / make deb           | OK       | OK        | OK           | #153          |
| rpm / deb install             | OK       | OK        | OK           | #159          |
| make rpm from dist tarball    | OK       | OK        | OK           | OK            |
| service kimchid start         | OK       | OK        | OK           | OK            |
| **Authentication** |
| Authenticate over HTTP        | OK       | OK        | OK           | OK            |
| Authenticate over HTTPS       | OK       | OK        | OK           | OK            |
| Authenticate as root          |          | OK        |(Not enabled) | OK            |
| Change language at login      | #26      | #26       | #26          | #26           | 
| **VM Templates**|
| New template from local path  | OK       | OK        | OK           | OK            |
| Shallow scan choose file      | OK       | OK        | OK           | OK            |
| Shallow scan choose link      | OK       | #149      | #149         | OK            |
| Update template name          |          | OK        | OK           | OK            |
| Delete template               | OK       | OK        | OK           | OK            |
| **VM lifecycle** |
| Create VM                     | #24      | OK        | OK           | OK            |
| Start VM                      | OK       | OK        | #24          | OK            |
| Stop VM                       | OK       | OK        | OK           | OK            |
| Delete VM                     | OK       | #150      | #150         | #150          |
| Screenshot                    | #134     | OK        | OK           | OK            |
| VNC                           |          | OK        | OK           | OK            |
| CPU Usage display             | OK       | OK        | OK           | OK            |
| Network bandwidth display     | #139     | OK        | OK           | OK            |
| Storage bandwidth display     | #140     | OK        | OK           | OK            |
| **Storage UI** |
| Deactivate/Activate 'default' pool |     | OK        | OK           | OK            |
| View volumes for a pool       |          | OK        | OK           | OK            |
| Create a new pool             |          | OK        | OK           | OK            |
| Delete a pool                 |          | OK        | OK           | OK            |