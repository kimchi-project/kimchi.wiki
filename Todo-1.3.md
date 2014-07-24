1.3 Sprint 1 (ends 07/23/14)
------------
1. **Backend**
    - [x] Update /login API to return user's roles (alinefm)
    - [x] Authorization: Add API to list system users and groups (commit fe2fd1db)
    - [x] Authorization: Add API to assign users/groups to a VM (commit 4c7c402)
    - [ ] Authorization: Filter VMs according to logged user and users/groups info (cd1)
    - [ ] ISO pool: add trigger to fix ISO permission when new file is added to pool (lvroyce)
    - [ ] Create template from img file (lvroyce)
    - [x] VM ticket support (Sheldon Feng)
        * Still need to update novnc/spice code (task added to sprint 2)
    - [ ] Host device passthrough(PCI passthrough) (Zhengsheng Zhou)
    - [x] Rename debug reports (Hongliang)
    
1. **UI**
    - [ ] VM Edit: Enable PCI passthrough support (Yu Xin)
    - [x] Authorization: remove host/template tabs for non-root users (wenwang)
    - [x] Authorization: remove actions menu from storage/network tabs for non-rooot users (wenwang)
    - [x] Authorization: remove [+] icon from non-root users view (wenwang)
    - [x] Authorization: allow admin user specify users/groups to a VM when it is powered off (Yu Xin)
        * The user should be able to edit permission settings when VM is running (task added to sprint 2)
    - [x] Rename debug reports (Hongliang)
    
1.3 Sprint 1 Stabilization (ends 08/13/14)
------------
Check out the bugs targeted for 1.3 release: https://github.com/kimchi-project/kimchi/issues?milestone=14&state=open

1.3 Sprint 2 (ends 09/03/14)
------------
1. **Backend**
    - [ ] ISO pool: Support to download ISO from URL    
    - [ ] Create template from VM (alinefm)
    - [ ] Discover Kimchi peers（alinefm)
    - [ ] Asynchronous event notify（Sheldon Feng/Zhengsheng Zhou）
    - [ ] ISO pool: Support to upload ISO
    - [ ] Migration（Simon Jin)

1. **UI**
    - [ ] Improve Host device passthrough(PCI passthrough)
    - [ ] Authorization: Allow admin user change permission settings when VM is running
    - [ ] VM ticket: update novnc/spice code (sheldon)
    - [ ] ISO pool: Support to download ISO from URL (Hong Liang)
    - [ ] List Kimchi peers
    - [ ] Asynchronous event notify（WenWang）
    - [ ] ISO pool: Support to upload ISO (Hong Liang)
    - [ ] Display iSCSI targets when iSCSI server is provided (backend done in 3c6c5c)

1.3 Sprint 2 Stabilization (ends 09/24/14)
------------
Check out the bugs targeted for 1.3 release: https://github.com/kimchi-project/kimchi/issues?milestone=14&state=open

1.3 Stabilization
------------
1. **Backend**
    - [ ] Add firewall configuration for openSUSE
    - [ ] Resources integrity

1. **UI**
    - [ ] Allow delete multiple debug reports at once
    - [ ] Warn user about template integrity
    - [ ] [Update UI to make use of enriched responses](https://github.com/kimchi-project/kimchi/issues/17)                           
    - [ ] Restructure host tab
    - [ ] Responsive design