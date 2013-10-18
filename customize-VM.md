kimchi creates an easy on-ramp for new virtualization admins to adopt KVM.  

**onramp orientation:**
* Means we aspire to provide an easy way for someone new to KVM, virtualization, and even Linux to get started using KVM productively without spending hours reading.  
* means asking for a minimum of input.  providing reasonable defaults if at all possible. 

kimchi create vm from a template.  
So user can custom VM by custom template before they create VM.  
Also then can custom VM by edit the VM after they create VM.   

Suggest we adopt a tree structure, CPU, memory and devices are exposed as child node of vm, such as:
>    /vms/vm-1/cdroms/cdrom-1  
>    /vms/vm-1/cpus/1  
>    /vms/vm-1/disks/disk-1  

For example when manipulating cdrom:   
>    UPDATE {'path': ''} /vms/vm-1/cdroms/cdrom-1--> to eject the iso  
>    UPDATE {'path': '/root/ubuntu.iso'} /vms/vm-1/cdroms/cdrom-1-->to change or insert a media  
>    POST {'path':'abcd', 'bus': 'ide', 'name': 'cdrom-2'} /vms/vm-1/cdroms/ --> to attach a new cdrom  
>    DELETE {} /vms/vm-1/cdroms/cdrom-1-->to detach a cdrom  

Only status and feilds of VM itself will be updated through vm's URI.


**we should be careful, some parameters may be not edited when VM is running** 

Edit VM is a big feature. We need to describe this in detail. We should split this into several tasks.
We need serveral developers to take different tasks.
### EDIT items[TODO] 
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
