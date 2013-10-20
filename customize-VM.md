### Necessity of customization  
Users created VM out of VM template, which is handy for entry user, but may not satisfy advanced use cases.  
To sum up, users want to customize VM out of following reasons:  
(1)Utilize devices/infrastructures which are not defined in template, e.g. tty console, additional disks, etc.  
(2)Gain better performance out of tunning guest, e.g. reserve disk/interface bandwidth, pin cpu, etc.  

### Organization of sub-resources and REST api exposition  
As resources in guest can be classified into several categories(CPUs, disks, cdroms, console ,coredumps, snapshots etc), we can adopt a tree structure making each category a child resource of the VM. Every sub-resource is responsible for its own operation/status, also may has its own sub-resource.  
Possible URIs for sub-resources are:  
>    /vms/vm-1/cdroms/cdrom-1  
>    /vms/vm-1/cpus/1  
>    /vms/vm-1/snapshots/snapshot-1/parent

Take the example of manipulating cdrom, the REST API may be like this:   
>    UPDATE {'path': ''} /vms/vm-1/cdroms/cdrom-1--> to eject the iso  
>    UPDATE {'path': '/root/ubuntu.iso'} /vms/vm-1/cdroms/cdrom-1-->to change or insert a media  
>    POST {'path':'abcd', 'bus': 'ide', 'name': 'cdrom-2'} /vms/vm-1/cdroms/ --> to attach a new cdrom  
>    DELETE {} /vms/vm-1/cdroms/cdrom-1-->to detach a cdrom  

Only status and feilds of VM itself will be updated through vm's URI.

###  Editable sub resources of guest
Sub resources can be classified to be function targeted or performance targeted. Performance targeted ones can be put in a single tunning tab.  
#### Guest metadata/config:
* Guest name  
* boot order  
* host name  
* autostart configuration  
#### Memory:  
* memory allocation(max)  
* memory backing(hugepages, shared, locked)  
* memory tunning(guarentee and limit)  
* numa node tunning  
#### CPU:     
* CPU pin: cpu sets, quota, share  
* model and topology: cpu feature, model  
* numa  
#### Hard drives, floppy disks, CDROMs  
* detach/attach  
* mirroring/encryption  
* driver specification: cache mode, io policy, etc  
* iotune: rw speed  
* Other detailed functions  
#### Shared host filesystems  
* type  
* source  
* drvier  
* quota limits  
#### network:  
    will support after the basic network REST API is merged. 
    Edit, delete and add a network for VM 
#### Consoles, serial, parallel & channel devices  
Need to be specified.  
#### Watch dog devices  
#### Graphics  
