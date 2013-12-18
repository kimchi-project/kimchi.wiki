**Guests** 

1. [Customize/Edit](https://github.com/kimchi-project/kimchi/wiki/customize-VM) - [issue 63](https://github.com/kimchi-project/kimchi/issues/63)
1. Clone
1. Resize lun
1. [migrate to remote system](https://github.com/kimchi-project/kimchi/wiki/Live-migration)
1. add dynamic resources
1. Convert another hypervisor's image  

**Templates**  

1. [Clone](https://github.com/kimchi-project/kimchi/issues/196)

**Framework**  

1. Packaging
    * (aglitke) Fedora
    * (pvital) openSUSE
    * debian
1. Improve Mobile device support
1. Search/Sort/Filter/tag resources
1. [History data view](https://github.com/kimchi-project/kimchi/wiki/Histroy-data-view) (Ming)
1. [storage volume attach and detach](https://github.com/kimchi-project/kimchi/wiki/Storage-volume-attachment-and-detachment) (Royce)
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

**Storage**  

1. Basic Storage Volume Management UI 
  * List
  * Delete
  * Resize

**Host**  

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
