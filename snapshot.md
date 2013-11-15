[libvirt snapshot](http://libvirt.org/formatsnapshot.html)
### 3 types of snapshots:
**disk snapshot**  
    Contents of disks (whether a subset or all disks associated with the domain) are saved at a given point of time, and can be restored back to that state.  
**memory state (or VM state)**  
    Tracks only the state of RAM and all other resources in use by the VM.   
**system checkpoint**  
    A combination of disk snapshots for all disks as well as VM memory state.  

### TODO
#### base REST API
* create- create a new snapshot for VM. 
    support live Snapshots.  
    Raw and qcow2 volumes can be the basis of a snapshot but only qcow2 volumes can be snapshots themselves.  
    there are several flags to create a snapshot for VM as follow:
>         "redefine": libvirt.VIR_DOMAIN__CREATE_REDEFINE   
>         "current": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_CURRENT  
>         "no-metadata": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_NO_METADATA  
>         "halt": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_HALT  
>         "disk-only": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_DISK_ONLY  
>         "reuse-external": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_REUSE_EXT  
>         "quiesce": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_QUIESCE  
>         "atomic": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_ATOMIC  
>         "live": libvirt.VIR_DOMAIN_SNAPSHOT_CREATE_LIVE    

    we should define a default. flags = "halt" + "disk-only" ?

* list_all- list all  Snapshots. we had better get the Snapshots topology. such as        
>         a  
>         |  
>         b  
>        / \  
>       c   d  
>      / \   \  
>     e   f   g  
>----------------   

* delete- delete a snapshot.  we should consider how to delete a snapshot with descendants.  
such as we want to delete b.
    * just delete b, and merge b into c and d
    * delete b and b's descendants c,d,e,f and g, just leave a.
    * delete b's descendants c,d,e,f and g 
* current- get the current snapshot of a VM
* parent-  get all snapshot of a VM.  
* children - get all children of a snapshot
    * just get b's children c and d.
    * get b's descendants c,d,e,f and g
* lookup- get the detail of a VM snapshot.  
* revert- revert to a certain shapshot.    

#### extension REST API
* merge- 


