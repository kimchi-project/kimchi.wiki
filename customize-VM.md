kimchi creates an easy on-ramp for new virtualization admins to adopt KVM.  

**onramp orientation:**
* Means we aspire to provide an easy way for someone new to KVM, virtualization, and even Linux to get started using KVM productively without spending hours reading.  
* means asking for a minimum of input.  providing reasonable defaults if at all possible. 

kimchi create vm from a template.  
So user can custom VM by custom template before they create VM.  
Also then can custom VM by edit the VM after they create VM.   
**we should be careful, some parameters maybe not edited when VM is running  ** 
   
    * name: name will be changed.  
    as discussed in mailing list, Adam agreed to adopt an unchanged UUID for resource instead of name, REF:[project-burnet] [PATCH v3 1/7] vm-rename: change API.md document 
    * memory: can be edited.
    * icon:  can be edited
    * graphics: can be edited, vnc or spice. 
    * Manage CDROM media in VMb   
        * Kimchi VMs come equipped with a CD-ROM drive but the API and UI lacks a way to manage the media that is inserted in the drive. We need to create an API to attach and detach media to/from the cdrom and show which storage volume is currently attached (if any).
    * set the boot order of disk devices
    * other items.
