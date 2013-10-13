kimchi creates an easy on-ramp for new virtualization admins to adopt KVM.  

**onramp orientation:**
* Means we aspire to provide an easy way for someone new to KVM, virtualization, and even Linux to get started using KVM productively without spending hours reading.  
* means asking for a minimum of input.  providing reasonable defaults if at all possible. 

kimchi create vm from a template.  
So user can custom VM by custom template before they create VM.  
Also then can custom VM by edit the VM after they create VM.

### custom template
template creation:
* Notice on template creation we really only ask for name, and ISO 
* everything else is defaulted for the user, but can be edited later.  

now kimchi can just edit the template name, CPU numbers and memory size.  
**More need to be edited[TODO]**
* custom storage pool
* custom network
* folder: A virtual path which can be used to organize Templates in the user
      interface.  The format is an array of path components.
* icon: A URI to a PNG image representing this template. 
* os_distro: if the operating system distribution is unknown, it should be edited. 
* os_version: If he version of the operating system distribution is unknown, it should be edited.
* cdrom: A volume name or URI to an ISO image, should not be edited.
* disks: An array of requested disks with the following optional fields
      (either *size* or *volume* must be specified):
    * index: The device index
    * size: The device size in GB
    * volume: A volume name that contains the initial disk contents

### custom VM[TODO]
    * name: should be edited?
    * memory: can be edited.
    * icon:  can be edited
    * graphics: can be edited, vnc or spice. 
    * Manage CDROM media in VMb   
        * Kimchi VMs come equipped with a CD-ROM drive but the API and UI lacks a way to manage the media that is inserted in the drive. We need to create an API to attach and detach media to/from the cdrom and show which storage volume is currently attached (if any).    
    * set the boot order of disk devices
    * other items.
