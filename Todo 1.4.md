1.4 Development Phase (ends 11/19/14)
------------
For reference:
- [http://lists.ovirt.org/pipermail/kimchi-devel/2014-September/007995.html](http://lists.ovirt.org/pipermail/kimchi-devel/2014-September/007995.html)
- [http://lists.ovirt.org/pipermail/kimchi-devel/2014-September/008004.html](http://lists.ovirt.org/pipermail/kimchi-devel/2014-September/008004.html)

**Backend**
- [x] PCI passthrough (zhshzhou)
- [ ] SMT support (christy)
- [x] Reduce imported code (alinefm)
- [ ] VM Template refactor (alinefm)
- [x] Guest disk hot plug (depends on VM template refactor) (royce)
- [ ] Allow user adds disks from different pools to a Template (depends on VM template refactor) (vianac)
- [x] Guest cloning (vianac)
- [ ] Snapshot support (vianac)
- [ ] MockModel refactor (alinefm)
- [ ] LDAP authentication support (royce)
- [ ] Allow user changes graphics type on guest (baude)
- [ ] Add support for serial console (baude)
- [ ] Select custom mac address on guest network interface (baude)
    - It is a requirement for netboot
- [ ] Live migration investigation
- [ ] Move iSCSI/SCSI volume selection to VM creation instead of Template view
- [ ] Prevent disks from being added more than once to guest (christy)

**UI**
- [ ] Fix and upload file to a storage pool（wenwang)
- [x] PCI passthough UI (YuXin)
- [x] Guest disk hot plug UI(wenwang)
- [ ] UI to allow user adds disks from different pools to a Template(wenwang)
- [x] Guest clonning (YuXin)
- [ ] Snapshot UI
- [ ] Change page header to to new UI design (YuXin)
- [ ] LDAP authorization will require a re-design on guest "Permission" tab (royce)
- [ ] Graphics support on VM Edit (royce)
- [ ] Add serial as a valid graphics type (YuXin)
- [ ] Allow user select a custom mac when adding a new network interface (royce)
- [ ] Move iSCSI/SCSI volume selection to VM creation instead of Template view(wenwang)