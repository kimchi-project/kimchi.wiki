1.2 Sprint 1 (ends 01/08/14)
------------
1. **Backend**
    - (COMPLETE) (apporc) [Spice support](https://github.com/kimchi-project/kimchi/wiki/Guest-access#spice-display-todo) 
    	- (meina) [websocket proxying directly from the cherrypy server on its given port](https://github.com/kimchi-project/kimchi/wiki/Firewall-configure#fix-novnc-random-port)
    - (COMPLETED) (zhshzhou) iSCSI storage pool
    - (COMPLETED) (mark) Bridges VLAN tagging
        - Reference: http://libvirt.org/formatnetwork.html (in 'Setting VLAN tag (on supported network types only)' section)
    - (COMPLETED) [Add network to edit Template](https://github.com/kimchi-project/kimchi/wiki/template-cloning-and-customization)
    - (COMPLETED) (royce) Discover available storage server targets
    
1. **UI**
    - (COMPLETE) (yxh) jQuery widget
        - Customize jquery ui widgets to match kimchi UI style.
        - For any reusable common UI component in Kimchi, make it a jquery widget.
    - (COMPLETE) (meina) Spice support
    - (COMPLETE) Add network to edit Template
    - (COMPLETED) (meina) iSCSI storage pool UI
    - (COMPLETED) (meina) List export paths for NFS storage pool (provided by storage servers)

1.2 Sprint 2 (ends 01/29/14)
------------
1. **Backend**
    - (COMPLETED) (Sheldon & royce）img search permission
    - (COMPLETED) (alinefm) Restructure backend model (framework)
    - (COMPLETED) (sheldon) [Add/remove network from guest](https://github.com/kimchi-project/kimchi/wiki/Network-management)
    - (COMPLETED) Prevalidate permission when create NFS pool
    - ** NFS pool: Add kimchi group when installation  
    - ** (pradeep) Support Image_formats  in template
1. **UI**
    - [(DROPPED)](http://lists.ovirt.org/pipermail/kimchi-devel/2014-January/001513.html) (yxh) jQuery widget
        - Apply jquery ui widgets created in kimchi.
        - Import 3rd party jquery widget library.

1.2 Sprint 3 (ends 02/19/14)
------------
1. **Backend**
    - (COMPLETED) (rotru) FC storage pool
        - [Description and Use Cases](https://github.com/kimchi-project/kimchi/wiki/Kimchi-Fibre-Channel-Pools)
        - Reference: http://wiki.libvirt.org/page/NPIV_in_libvirt#NPIV_in_libvirt
    - (COMPLETED) (pvital) Update system (yum, apt, zypper)
    - (COMPLETED) (lagarcia) [Basic authorization](https://github.com/kimchi-project/kimchi/wiki/authorization)
        - Reference: http://tools.cherrypy.org/wiki/RestfulAuth
    - (COMPLETED) (vianac) Building the help manual
    - (COMPLETED) (alinefm) [Improve error feedback](https://github.com/kimchi-project/kimchi/wiki/refactor-exception)
    - (COMPLETED) (daniel) Add disk to an existing logical storage pool
    - (COMPLETED) (pvital) Register YUM, apt, zypper repos
    - (COMPLETED) (rotru) [Manage guest CDROM device](https://github.com/kimchi-project/kimchi/wiki/customize-VM)
        - REST API to show current CD and allow detach and attach of another ISO Volume
    - (COMPLETED) ** (sheldon) [Template cloning and customization](https://github.com/kimchi-project/kimchi/wiki/template-cloning-and-customization)
1. **UI**
    - (YuXin) FC storage pool UI
    - VM Edit: Add/remove network from guest
    - (hlw) Update system UI
      * Patch sent: [PATCH] UI: Host Software Update Support
    - (YuXin)Manage authorization settings
    - Surfacing the help in the UI
    - (YuXin)Update UI to make use of enriched responses
        * [The messageField should show more failed information.](https://github.com/kimchi-project/kimchi/issues/17)
    - VM Edit: show current CDROM attached to guest and allow attach/detach another iso volume
    - (hlw) Add/remove/edit repos UI
    - (YuXin)Storage Pool Edit: allow add new disk to an existing logical pool
    - ** Template clone UI

1.2 Sprint 4 (ends 03/12/14)
------------
1. **Backend**
    - Implement integrity verification:
        - don't disable network/storagpool used by guest/template
        - verify template integrity: cdrom path exists
    - [Firewall configure and noVNC random port fix](https://github.com/kimchi-project/kimchi/wiki/Firewall-configure)    
        - (COMPLETED) (mark) noVNC random port fix
        - (eli) Firewall configure
    - ** (alinefm) Create template from VM
    - ** (sheldon) [Snapshot support](https://github.com/kimchi-project/kimchi/wiki/snapshot)
    	- take a snapshot
    	- restore a snapshot
    	- manage snapshots (update, delete)
    - ** (royce) [storage volume attach and detach](https://github.com/kimchi-project/kimchi/wiki/Storage-volume-attachment-and-detachment)
    - ** (Sheldon&Ming) [Discover kimchi servers on same network](https://github.com/kimchi-project/kimchi/wiki/Federation-support)
    - ** (alinefm) Clone guest

1. **UI**
    - ** (meina) VM edit: list and attach/detach storage volume
    - *** Responsive web design
        - Use always relative size to UI widgets to enable resizing on browser
        - Use @media to specify UI for different screen sizes
    - *** Snapshot support
        - List/add/remove snapshots
        - VM Edit: snapshot revert
    - ** Display discovered kimchi servers on UI
    - ** [Enhancement: Icons List](https://github.com/kimchi-project/kimchi/issues/231)

------------
* **  Low priority
* *** Require a lot of work - specially on UI

