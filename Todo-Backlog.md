**Guests** 

1. [Customize/Edit](https://github.com/kimchi-project/kimchi/wiki/customize-VM) - [issue 63](https://github.com/kimchi-project/kimchi/issues/63)
1. [VM screen shoot customization in UI](https://github.com/kimchi-project/kimchi/wiki/VM-screen-shot-customization-in-UI)
    * UI (Hongliang)
    * backend (Ming)
1. Clone
1. Resize lun
1. [migrate to remote system](https://github.com/kimchi-project/kimchi/wiki/Live-migration)
1. add dynamic resources
1. (royce) [storage volume attach and detach](https://github.com/kimchi-project/kimchi/wiki/Storage-volume-attachment-and-detachment)
1. Display each VM memory utilization in Guest tab
1. Convert another hypervisor's image  
1. [Snapshot support](https://github.com/kimchi-project/kimchi/wiki/snapshot)
   * Create, restore, delete [manage] snapshots
1. shutdown the vm.(now we just support force poweroff. we need gracefully poweroff.)

**Templates**  

1. [Clone](https://github.com/kimchi-project/kimchi/issues/196)
1. (alinefm) Create template from VM
1. [Enhancement: Icons List](https://github.com/kimchi-project/kimchi/issues/231)
1. Import existed disk image and make template from it

**Framework**  

1. Packaging
    * (aglitke) Fedora
    * (pvital) openSUSE
    * debian
1. Improve Mobile device support
1. Search/Sort/Filter/tag resources
1. Responsive web design
   * Use always relative size to UI widgets to enable resizing on browser
   * Use @media to specify UI for different screen sizes
1. Save/Restore server session when Kimchi server 'stops' gracefully.
    * Resulting from use of RAMSession
    * http://lists.ovirt.org/pipermail/kimchi-devel/2014-February/002985.html
1. Download iso/image disk and make it available in ootb ISO pool.

**Network**  

1. static and dynamic config of host devices
1. Basic NIC configuration                                                                            
    * Once NIC is selected, allows for configuration of its IP, Netmask, Gateway and DNS.

**Storage**  

1. Basic Storage Volume Management UI 
  * List
  * Delete
  * Resize
1. Create a logical pool from an existent VG
  * Reference: http://ailoo.net/2011/02/use-a-lvm-volume-group-with-libvirt/

**Host**  

1. [History data view](https://github.com/kimchi-project/kimchi/wiki/Histroy-data-view) (Ming)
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
1. Implement Debug Report renaming
1. Add overall and detailed views to indicate progress on update packages section

**Node**  

1. ovirt-node installer
1. define peers
1. [Discover kimchi servers on same network](https://github.com/kimchi-project/kimchi/wiki/Federation-support)

**Security**  

root users: console settings and virtualization resources management
	full access to 'Host', 'Guests', 'Templates', 'Storage', 'Network'
	all root users can see all the guests, templates, storage pools and volumns, networks no matter who created it
	for created vms, assign to non-root users with either an admin or user role
                    
non-root users: manage or use VMs assigned to them
        admin role: edit & delete their VMs
        user role: stop, start, vnc their VMs
        they only have access to 'Guests' tab
        In 'Guests' tab, only list VMs that they have a admin or user role
