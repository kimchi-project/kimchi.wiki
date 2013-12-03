Kimchi allows user to create a VM from the template and the template is
predefined by the user with several disks. In the creation process of
the VM, Kimchi generate the storage volumes inside the storage pool
which is specified by the template 'storagepool' parameter. The storage
volumes then be mapped into the disks predefined in the template. In
this creation process, the user don't need to care much about the
storage volumes. However, in some cases, user need to maintain the
storage volumes of an existing VM
including attaching and detaching a storage volume to a specific VM.

A new collection will be created under VM like "/VMs/VM1/disks", the
disk resource will be like "/VMs/VM1/disks/disk1"

1) Attaching a storage volume to a VM:
POST /VMs/VM1/disks
{
"name": "disk1",
"storage_pool": "foo_pool",
"storage_volume" "foo_volume"
}


2) Detaching a storage volume to a VM:
DELETE /VMs/vm1/disks/disk1:
{
"wipe_or_not": "yes"
}

Note: an active disk can not be detached

3) Get /VMs/VM1/disk/disk1:
{
"storage_pool": "foo_pool",
"storage_volume" "foo_volume"
}


Note: we still need to evaluate several issues:

1) Do we support storage volumes from different storage pools to be
attached to the same VM?

2) Do we support to tag the storage volume to be exclusive for one VM
only or shareable to multiple VMs?

3) Do we support attach/detach a storage volume to/from a running VM?
