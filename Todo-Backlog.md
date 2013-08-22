##Todo Backlog
**Guests**  

1. [display storage usage](https://github.com/kimchi-project/kimchi/issues/12)
 * Remove per mailing list discussion
1. Display network traffic 
 * Where would this appear in the UI?  Is this really high priority enough for 1.0?
1. [create VM with ww language name](https://github.com/kimchi-project/kimchi/issues/54)

**Templates**  

1. Create from streamed Internet ISO by selecting distro/version
 * Need to check with Anthony if upstream qemu can support this and how to detect support.
 * I think this should push to 1.1.
1. Local ISO discovery
1. update method (fix by [4d78ca5](https://github.com/kimchi-project/kimchi/commit/4d78ca5e4edd1f6864613d662fda9ee76282eb2a))

**Framework**  

1. [SSL](https://github.com/kimchi-project/kimchi/issues/50)
1. [Improved error feedback](https://github.com/kimchi-project/kimchi/issues/17)
1. [Authentication](https://github.com/kimchi-project/kimchi/issues/45)
1. List view
 * This needs elaboration
1. [Language selection](https://github.com/kimchi-project/kimchi/issues/26)
1. [static content caching](https://github.com/kimchi-project/kimchi/issues/70)

**Network**  

1. basic config UI
 * What are the user stories that we want to enable?

**Storage**  

1. NFS
 * What?  Create NFS Storage Pool?
1. Basic Storage Pool Management UI (List, Create, Delete)
1. Basic Storage Volume Management UI (List, Delete)

##September Extended
**Guests**  

1. take a snapshot
1. restore a snapshot
1. manage snapshots (edit, update, delete)
1. Clone
1. Resize lun

**Framework**  

1. Mobile device support
 * This is already supposed to be a core design tenet.  What is not currently working and can we fix it for 1.0?
1. Search/Sort/Filter/tag

**Network**  

1. static and dynamic config of host devices


##December
**Guests**  

1. [display memory usage](https://github.com/kimchi-project/kimchi/issues/13)
1. migrate to remote system
1. Display disk i/o
1. add dynamic resources
1. Convert another hypervisor's image

**Framework**  

1. Authorization

**Network**  

1. configure bridges
1. define which guests access bridges

**Storage**  

1. iSCSI

**Host**  

1. shutdown/reboot
1. obtain debug report
1. view logs
1. software update
1. hardware report
1. backup configuration
1. AJAX shell
1. VNC
1. Monitoring: CPU/Memory/Network/Storage Capacity/Storage IO

**Node**  

1. ovirt-node installer
1. define peers
1. discover peers
