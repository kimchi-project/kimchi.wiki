**Guests** 

1. Manage VM CDROM device (guests)
    * REST API to show current CD and allow detach and attach of another ISO Volume
    * UI: Show currently attached CDROM Storage Vol
    * UI: In edit VM, allow user to attach/detach a CDROM device
1. [Spice support](https://github.com/kimchi-project/kimchi/wiki/Guest-access#spice-display-todo) (guests) 
    * (approc) [websocket proxying directly from the cherrypy server on its given port](https://github.com/kimchi-project/kimchi/wiki/Firewall-configure#fix-novnc-random-port)
    * (approc And Meina) [Spice support in backend and UI](https://github.com/kimchi-project/kimchi/wiki/Guest-access#spice-display-todo)
1. [Customize/Edit](https://github.com/kimchi-project/kimchi/wiki/customize-VM) - [issue 63](https://github.com/kimchi-project/kimchi/issues/63)
1. (sheldon)[Snapshots](https://github.com/kimchi-project/kimchi/wiki/snapshot)
  * take a snapshot
  * restore a snapshot
  * manage snapshots (edit, update, delete)
1. Clone
1. Resize lun
1. [migrate to remote system](https://github.com/kimchi-project/kimchi/wiki/Live-migration)
1. add dynamic resources
1. Convert another hypervisor's image
1. (Royce)Discover available storage server targets
1. NFS permission and prevalidation  
   * Add kimchi group when installation  
   * Prevalidate permission when create nfs pool  

**Templates**  

1. [Clone](https://github.com/kimchi-project/kimchi/issues/196)
1. Create template from guest

**Framework**  

1. Restructure Backend model (framework)
    * (alinefm) Eliminate redundancy and make improvements
1. Add list view (framework)
    * (yxh)Create jQueryUI objects for UI elements. Use them.
1. [Improved error feedback](https://github.com/kimchi-project/kimchi/issues/17) (framework)
    * (alinefm) [refactor exception [release 1.1]](https://github.com/kimchi-project/kimchi/wiki/refactor-exception-%5Brelease-1.1%5D)
    * (HLW) Update UI to make use of enriched responses
        * [PATCH] Issue #17: The messageField Should Show More Failed Info
1. Packaging
    * (aglitke) Fedora
    * (pvital) openSUSE
    * debian
1. [Authorization](https://github.com/kimchi-project/kimchi/wiki/authorization)(Ming)
1. Improve Mobile device support
1. Search/Sort/Filter/tag resources
1. [History data view](https://github.com/kimchi-project/kimchi/wiki/Histroy-data-view) (Ming)
1. [Federation support](https://github.com/kimchi-project/kimchi/wiki/Federation-support) (Ming and Sheldon)
1. [storage volume attach and detach](https://github.com/kimchi-project/kimchi/wiki/Storage-volume-attachment-and-detachment) (Royce)
1. [Network-management](https://github.com/kimchi-project/kimchi/wiki/Network management)(Sheldon)
1. [Template cloning and customization](https://github.com/kimchi-project/kimchi/wiki/template-cloning-and-customization-%5B1.2%5D) （Sheldon）
1. [Firewall configure and noVNC random port fix](https://github.com/kimchi-project/kimchi/wiki/Firewall-configure)    
    * noVNC random port fix (Mark)    
    * Firewall configure  (Eli Qiao)    
1. [VM screen shoot customization in UI](https://github.com/kimchi-project/kimchi/wiki/VM-screen-shot-customization-in-UI)
    * UI (Hongliang)
    * backend (Ming)

**Network**  

1. static and dynamic config of host devices
1. Basic NIC configuration                                                                            
    * Once NIC is selected, allows for configuration of its IP, Netmask, Gateway and DNS.
1. Bridges VLAN tagging
    * Manage VLAN tags association to bridges.
1. VLAN tags to guests
    * Allow guests to leverage VLAN tags associated to bridges they are attached to. 

**Storage**  

1. iSCSI
1. Basic Storage Volume Management UI 
  * List
  * Delete
  * Resize
1. Create a new FC libvirt storage pool                                            
   * Allow for FC target specification.                                          
   * Associate the target with a storage pool.         

**Host**  

1. Add new yum repository (from ISO and from URL) (host)
    * (pvital) REST API to manage software repositories (yum and deb)
    * (pvital) Backend to add repository from local iso image
    * (hlw) UI to manage software repositories (linked from host tab)
1. Software update (host)
    * (pvital) REST API to get a list of updates and to approve all updates
    * (hlw) UI to install all updates
1. node: energy management policy (host)
    * Identify common command line tool that implements simple energy policy management
    * Extend REST API to allow user to choose a profile
    * Implement UI
1. Visualize, filter H/W events from sosreport                                     
    Bring up a list of all logged events ordered by time and severity.          
    Allows for further filtering of these events, either by severity type, or range of time.
    Modify the view, according to the query result.                             
    Allow for the selection of multiple events (or all), and produce a single file, to be downloaded.
1. hardware report
1. backup configuration
1. AJAX shell
1. VNC

**Node**  

1. ovirt-node installer
1. define peers
1. discover peers
