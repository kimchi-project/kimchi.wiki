1.1 Sprint 1
------------

1. Create with streamed Internet ISO by selecting distro/version
    * (Aline) Libvirt workaround
    * (Sheldon) API to list known iso templates
        * [PATCH V2 0/5] support distros 
    * (XD) UI to create a template from a known network iso
        * [PATCH] Create templates by shallow scan and os_distro&os_version

1. Create with streamed Internet ISO by entering custom URL
    * (Aline) Remote ISO OS detection
        * [PATCH 0/3 V3] isoinfo: Probe information from remote ISO file
    * (XD) Enable UI flows for ISO streaming

1. Local ISO discovery (deep scan)
    * (Royce) Deep scan
        * [RFC][PATCH 0/7] Deep scan support

1. Set a custom pool for a template
    * (XD) Allow a user editing a template to specify a custom storage pool

1. Create host tab
    * Design UI for a Host tab including:
        * Actions: Update, Reboot, Debug Report, etc.
        * Statistics: CPU, Memory, Network and Disk I/O

1. Host statistics
    * REST API for collecting Statistics
        * CPU utilization, Memory usage and swap, Network devices and bandwidth,
          Disk devices and bandwidth

1. Debug Reports
    * Backend and REST API to retrieve a Debug Report (sming)
    * UI to request a Debug Report

1. Add extension interface for Advanced host config
    * Dynamically extend REST API by adding python files to a plugins directory
    * Dynamically add tabs to the UI by adding new files to the UI

1.1 Sprint 2
------------

1. [Set custom virtual network for template](https://github.com/kimchi-project/kimchi/wiki/Create-guest-network#set-a-custom-network-for-a-template)
    * (XD) Allow a user editing a template to specify a network

1. [Create guest network](https://github.com/kimchi-project/kimchi/wiki/Create-guest-network)
    * (YXH) Private or Physical network: NAT or bridged 
    * (Sheldon) REST API for GET, POST, PUT 
        * [PATCH 0/6] support network
    * Basic management UI

1. Storage: New Storage Pool based on local disk
    * Discover unused local disks
    * REST API to represent available local storage
    * Backend logic to create a new storage pool given an unused disk
    * UI enhancements to create a storage pool from unused local disk

1. Storage: New Storage Pool based on NFS
    * Backend and API for creating NFS storage pools
    * UI enhancements to create an NFS storage pool
    * Handle stuck NFS mount points

1. host: shutdown/reboot
    * Backend and API to initiate shutdown and reboot
    * UI to initiate reboot and wait for server to restart
    * UI to initiate shutdown and display a message that server is shutting down

1. Add new yum repository (from ISO and from URL)
    * REST API to manage software repositories (yum and deb)
    * Backend to add repository from local iso image
    * UI to manage software repositories (linked from host tab)

1. Software update
    * REST API to get a list of updates and to approve all updates
    * UI to install all updates

1. node: energy management policy
    * Identify common command line tool that implements simple energy policy management
    * Extend REST API to allow user to choose a profile
    * Implement UI

1.1 Sprint 3
------------
1. Add list view

1. [Improved error feedback](https://github.com/kimchi-project/kimchi/issues/17)
    * [refactor exception [release 1.1]](https://github.com/kimchi-project/kimchi/wiki/refactor-exception-%5Brelease-1.1%5D)
    * (HLW) Update UI to make use of enriched responses
        * [PATCH] Issue #17: The messageField Should Show More Failed Info

1. [Spice support](https://github.com/kimchi-project/kimchi/wiki/Guest-access#spice-display-todo)
    * (TBD) [websocket proxying directly from the cherrypy server on its given port](https://github.com/kimchi-project/kimchi/wiki/Firewall-configure#fix-novnc-random-port)
    * (TBD) [Spice support in backend and UI](https://github.com/kimchi-project/kimchi/wiki/Guest-access#spice-display-todo)
1. Manage VM CDROM device
    * REST API to show current CD and allow detach and attach of another ISO Volume
    * UI: Show currently attached CDROM Storage Vol
    * UI: In edit VM, allow user to attach/detach a CDROM device