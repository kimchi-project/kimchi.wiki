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

###  Editable resources of guest
#### name:
    name will be changed.  
    as discussed in mailing list, Adam agreed to adopt an unchanged UUID for resource instead of name.
    REF:[project-burnet] [PATCH v3 1/7] vm-rename: change API.md document 
#### memory:  
    memory is more simple to edit. 
#### CPU:  
* model     
    default is the same with host? 
    but for nested, maybe this model same with host is not supported.
    Should we list all models for user to choose?
* CPU pin.  

#### icon:
    how to get the icons?

#### graphics:  
    vnc or spice.
    IP and Port of graphics can be edit? 

#### Manage CDROM media in VMb   
    Kimchi VMs come equipped with a CD-ROM drive but the API and UI lacks a way to manage the media that is inserted in the drive.   
    We need to create an API to attach and detach media to/from the cdrom and show which storage volume is currently attached (if any).

#### set the boot order of disk devices
    after the VM install, we should change the boot order of disk devices. 
    
#### network: 
    will support after the basic network REST API is merged. 
    Edit, delete and add a network for VM 

#### console:

#### other device.
