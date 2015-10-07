2.0 Development Phase (ends 11/25/15)
------------
**Backend**
- [ ] Wok framework
- [ ] Kimchi as a plugin
- [ ] Migrate Host tab to Ginger community and create gingerbase plugin
  * Ginger will extend the Host Tab (created by gingerbase) with its features
- [ ] Live migration
- [ ] Memory hotplug: Allow user to setup max memory value
- [ ] Guest memory utilization
- [ ] Create storage volume when attaching disk to a guest
- [ ] Attach multiples disks to a Template (rotru)
- [ ] Create logical pool from existing VG
- [ ] Add support to OVS brigde
- [ ] Add support to Linux brigde (ramonn)
- [ ] Add guest serial console support
- [ ] Extend Ginger Networking Functionality (Abhiram, Jayavardhan)
  * Configuration of HOST-NICs (ipv4, ipv6 via iproute2)
  * Add support for bond and VLAN
  * Add System z specific support for add/remove adapters since they are not being auto-detected. 
  * Start OVS and configure its uplinks
- [ ] Extend Ginger Storage Functionality (Harshal, Pawan)
  * Volume Groups: list, create, modify, delete
  * Filesystems: local fs: list, create, mount, unmount. Mount NFS.
  * Block devices: 
     * list (ID, type, size ...)
     * support for ECKD devices (System z specific): 
         * list, add, remove, format, partition
     * support for FCP-SCSI block devices:
         * architecture independent support for list, partition 
         * System z specific support for: 
              * add/remove SAN Adapters since they are not being auto-detected
              * add/remove LUNs since they are not being auto-detected due to the fact that 
                automatic LUN scan is disabled 
  * FCP-Tape support (System z specific): list, add, remove tape and tape-exchanger LUNs
  * Swap devices/configuration: list/display, change, show consumption 
  * iSCSI (initiator side) tbd
- [ ] Extend Debug-Data collection to include additional data for System z (Megha)

**UI**
- [ ] New UI Design (List view)
- [ ] Live migration
- [ ] Memory hotplug
- [ ] Display guest memory utilization
- [ ] Create storage volume when attaching disk to a guest
- [ ] Attach multiples disks to a Template
- [ ] Create logical pool from existing VG
- [ ] Display guest IP address for each network interface configured
- [ ] Display "Busy" indicator for storage pools
- [ ] Add support to OVS brigde
- [ ] Add support to Linux brigde
- [ ] Extend Ginger Networking Functionality (Atreyee, Jan)
  * Configuration of HOST-NICs (ipv4, ipv6 via iproute2)
  * Add support for bond and VLAN
  * Add System z specific support for add/remove adapters since they are not being auto-detected. 
  * Start OVS and configure its uplinks
- [ ] Extend Ginger Storage Functionality (Atreyee, Jan)
  * Volume Groups: list, create, modify, delete
  * Filesystems: local fs: list, create, mount, unmount. Mount NFS.
  * Block devices: 
     * list (ID, type, size ...)
     * support for ECKD devices (System z specific): 
         * list, add, remove, format, partition
     * support for FCP-SCSI block devices:
         * architecture independent support for list, partition 
         * System z specific support for: 
              * add/remove SAN Adapters since they are not being auto-detected
              * add/remove LUNs since they are not being auto-detected due to the fact that 
                automatic LUN scan is disabled 
  * FCP-Tape support (System z specific): list, add, remove tape and tape-exchanger LUNs
  * Swap devices/configuration: list/display, change, show consumption 