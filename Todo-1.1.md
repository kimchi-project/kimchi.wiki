1.1 Sprint 1
------------

1. (COMPLETE) [Set a custom pool for a template](https://github.com/kimchi-project/kimchi/issues/206) (templates)
    * (Royce) [PATCHv4 0/8] Template storage customization
    * (xd) Allow a user editing a template to specify a custom storage pool
    * [PATCHv5 0/8] Template storage customization

1. (COMPLETE) [Create with streamed Internet ISO by selecting distro/version](https://github.com/kimchi-project/kimchi/issues/207) (templates)
    * (Aline) Libvirt workaround
    * (Sheldon) API to list known iso templates
        * [PATCH V2 0/5] support distros 
    * (xd) UI to create a template from a known network iso
        * [PATCH] Create templates by shallow scan and os_distro&os_version

1. (COMPLETE) Basic interface support
    * (Sheldon) Backend support
        
1. (COMPLETE) [Create a template with streamed Internet ISO by entering custom URL](https://github.com/kimchi-project/kimchi/issues/208) (templates)
    * (Aline) Remote ISO OS detection
        * [PATCH 0/3 V3] isoinfo: Probe information from remote ISO file
    * (xd) Enable UI flows for ISO streaming

1. (COMPLETE) [Local ISO discovery](https://github.com/kimchi-project/kimchi/issues/209) (templates)
    * (Royce) Deep scan
        * [PATCHv3 0/4] Deep scan support
    * [PATCHv2 0/4] Deep scan support 

1. (COMPLETE) [Basic host management](https://github.com/kimchi-project/kimchi/issues/96) (host)
    * (Sheldon) Backend for Host Monitor:
        *  (Sheldon) Statistics: CPU

1. (COMPLETE) [Debug Reports](https://github.com/kimchi-project/kimchi/issues/210) (host)
    * (sming) Backend and REST API to retrieve a Debug Report 
    * (hlw) UI to request a Debug Report
    * [PATCH V13 0/5] Debug Reports

1.1 Sprint 2
------------

1. (COMPLETE) [Network support](https://github.com/kimchi-project/kimchi/issues/212)
    * (yxh) Private or Physical network: NAT or bridged 
    * (yxh) Basic management UI
    * (Sheldon) Backend for basic network support
        * [PATCH 0/6] support network
    * (xd) [Set custom virtual network for template](https://github.com/kimchi-project/kimchi/wiki/Create-guest-network#set-a-custom-network-for-a-template)
    * [PATCH 00/15] integrate all networking patches into one patch set

1. [Basic host management](https://github.com/kimchi-project/kimchi/issues/96) (host)
    * (hlw) Design UI for a Host tab including:
        * Actions: Update, Reboot, Debug Report, etc.
        * Statistics: CPU, Memory, Network and Disk I/O
        * UI to initiate reboot and wait for server to restart
        * UI to initiate shutdown and display a message that server is shutting down
        * [PATCH] UI: Host Monitoring
    * Backend for Host Monitor:
        * (abotega）Backend and API to initiate shutdown and reboot
        * (Sheldon) Statistics: Memory, Network and Disk I/O
            * [PATCH V2 0/3] get host memory consumption
            * [PATCH 0/3] host net throughput support
            * [PATCH 0/3] host disk io throughput support

1. (COMPLETE) [Add extension interface for Advanced host config](https://github.com/kimchi-project/kimchi/issues/211)  (host)
    * (mark) Dynamically extend REST API by adding python files to a plugins directory
        * [PATCH 1/2] Add a plugin mechanism for Kimchi server
    * (mnz) Dynamically add tabs to the UI by adding new files to the UI
        * [PATCH V3 0/9] Make the tabs auto-generate by create files in pages/tabs

1. (COMPLETE) [VM edit](https://github.com/kimchi-project/kimchi/issues/213)  (guest)
    * (Royce) support vm rename
        * [PATCHv4 0/5] vm-rename support
    * (hlw) Enable UI
        * [PATCH v3] VM Edit UI

1. (COMPLETE) [NFS Pool](https://github.com/kimchi-project/kimchi/issues/216) :New Storage Pool based on NFS (storage)
    * (pradeep) Backend and API for creating NFS storage pools
    * (pradeep) UI enhancements to create an NFS storage pool
        * [PATCH V6] NFS Pool
    
1. Storage: New Storage Pool based on local disk (storage)
    * (danielhb) Discover unused local disks
    * (danielhb) REST API to represent available local storage
    * (danielhb) Backend logic to create a new storage pool given an unused disk
        * [PATCHv2 0/2] StoragePool: local disk backend
    * (mnz) UI enhancements to create a storage pool from unused local disk

1. Add new yum repository (from ISO and from URL) (host)
    * (pvital) REST API to manage software repositories (yum and deb)
    * (pvital) Backend to add repository from local iso image
    * (hlw) UI to manage software repositories (linked from host tab)

1. Software update (host)
    * (pvital) REST API to get a list of updates and to approve all updates
    * (hlw) UI to install all updates
    
1. Restructure Backend model (framework)
    * (alinefm) Eliminate redundancy and make improvements

1. Packaging
    * (aglitke) Fedora
    * (pvital) openSUSE
    * debian

1.1 Sprint 3
------------
1. Add list view (framework)
    * (yxh)Create jQueryUI objects for UI elements. Use them.

1. node: energy management policy (host)
    * Identify common command line tool that implements simple energy policy management
    * Extend REST API to allow user to choose a profile
    * Implement UI

1. [Improved error feedback](https://github.com/kimchi-project/kimchi/issues/17) (framework)
    * (alinefm) [refactor exception [release 1.1]](https://github.com/kimchi-project/kimchi/wiki/refactor-exception-%5Brelease-1.1%5D)
    * (HLW) Update UI to make use of enriched responses
        * [PATCH] Issue #17: The messageField Should Show More Failed Info

1. Manage VM CDROM device (guests)
    * REST API to show current CD and allow detach and attach of another ISO Volume
    * UI: Show currently attached CDROM Storage Vol
    * UI: In edit VM, allow user to attach/detach a CDROM device

1. [Spice support](https://github.com/kimchi-project/kimchi/wiki/Guest-access#spice-display-todo) (guests) 
    * (approc) [websocket proxying directly from the cherrypy server on its given port](https://github.com/kimchi-project/kimchi/wiki/Firewall-configure#fix-novnc-random-port)
    * (approc) [Spice support in backend and UI](https://github.com/kimchi-project/kimchi/wiki/Guest-access#spice-display-todo)
