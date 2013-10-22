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
| autogen                       |          |           |              |               |
| make                          | OK       | OK        | OK           | OK            |
| make check                    | OK       |           |              |               |
| make rpm / make deb           | OK       | OK        | OK           |               |
| rpm / deb install             | OK       | OK        | OK           | OK            |
| autogen from dist tarball     |          |           |              |               |
| make from dist tarball        |          |           |              |               |
| make check from dist tarball  |          |           |              |               |
| make rpm from dist tarball    | OK       | OK        | OK           | OK            |
| service kimchid start         | #155     | OK        | OK           | OK            |
| **Authentication** |
| Authenticate over HTTP        | OK       | OK        | OK           | OK            |
| Authenticate over HTTPS       | OK       | OK        | OK           | OK            |
| Authenticate as root          | OK       | OK        |(Not enabled) | OK            |
| Change language at login      | OK       | OK        | OK           | OK            | 
| **VM Templates**|
| New template from local path  | OK       | OK        | OK           | OK            |
| Shallow scan choose file      | OK       | OK        | OK           | OK            |
| Shallow scan choose link      | OK       | OK        |              | OK            |
| Update template name          | OK       | OK        | OK           | OK            |
| Delete template               | OK       | OK        | OK           | OK            |
| **VM lifecycle** |
| Create VM                     | OK       | OK        | OK           | OK            |
| Start VM                      | Ok       | OK        |              | OK            |
| Stop VM                       | OK       | OK        | OK           | OK            |
| Delete VM                     |          |           |              |               |
| Screenshot                    | #134     | OK        | OK           | OK            |
| VNC                           | OK       | OK        | OK           | OK            |
| CPU Usage display             | OK       | OK        | OK           | OK            |
| Network bandwidth display     | OK       | OK        | OK           | OK            |
| Storage bandwidth display     | OK       | OK        | OK           | OK            |
| **Storage UI** |
| Deactivate/Activate 'default' pool |     | OK        | OK           | OK            |
| View volumes for a pool       | OK       | OK        | OK           | OK            |
| Create a new pool             | OK       | OK        | OK           | OK            |
| Delete a pool                 | OK       | OK        | OK           | OK            |