1.2.1 Sprint 1 (ends 04/23/14)
------------
1. **Backend**
    - [x] Add Version/build number (sheldon)
    - [x] Add mechanism to translate help pages (alinefm)
    - [x] CDROM limit devices (royce)
        - **Warn user about IDE limit** or use SCSI devices instead of IDE for CDROM
    - [x] VM Edit: CPU and memory (rotru)
    - [x] [Manage guest disks](https://github.com/kimchi-project/kimchi/wiki/Storage-volume-attachment-and-detachment) (royce)
    - [x] [History data view](https://github.com/kimchi-project/kimchi/issues/314) (alinefm)
    - [x] Authorization: Add users and groups to VMs (vianac/alinefm)
    - [ ] Migration: investigate how discover Kimchi peers (sheldon/ming)
    
1. **UI**
    - [x] [Template clone](https://github.com/kimchi-project/kimchi/issues/196) (adamkingit)
    - [x] Extend logical storage pool (hlwanghl)
    - [x] VM Edit: Manage guest network interfaces (YuXinHuo)
    - [x] Display version/build number in UI (adamkingit)
    - [x] Display help pages according to user language  (alinefm)
    - [x] VM Edit: CPU and memory  (adamkingit)
    - [x] Manage guest disks (Royce)
    - [x] [Display history data](https://github.com/kimchi-project/kimchi/issues/314) (adamkingit)
    - [ ] Authorization: Properly display UI for non-root users (hlwanghl)

1.2.1 Sprint 2 (ends 06/04/14)
------------
1. **Backend**
    - [ ] ~~Authorization: List VMs according to its users/groups (vianac)~~ (moved to next release)
    - [ ] Rename debug reports (Hongliang)
    - [ ] List iSCSI targets available for initiator while creating iSCSI Pool (shaohef)
    - [x] [Create a default pool for ISO images ootb](https://github.com/kimchi-project/kimchi/issues/313)(royce)
    - [x] [Network template and local template should be distinguished](https://github.com/kimchi-project/kimchi/issues/250) (YuXinHuo/shaohef)
    - [x] Support CDROM eject (royce)
    - [ ] ~~Secure VM connection (shaohef)~~ (moved to next release)
    - [ ] ~~PCI passthrough (zhengsheng)~~ (moved to next release)

1. **UI**
    - [ ] Enable rename debug reports button (Hongliang)
    - [ ] Display iSCSI targets when iSCSI server is provided
    - [x] [debug report: kimchi UI should not waiting while generating reports](https://github.com/kimchi-project/kimchi/issues/296) (wenwang)
    - [x] Properly display about template type (local or remote) using icon or text information (sheldon)
    - [x] Login flow: Switch to a traditional login flow (YuXin)
        - Display a dedicated login window and redirect user after login succeed (instead of displaying login window on top of Kimchi page)

1.2.1 Stabilization
------------
1. **Backend**
    - [ ] Add firewall configuration for openSUSE
    - [ ] Resources integrity
    - [ ] Bug fixes

1. **UI**
    - [ ] Allow delete multiple debug reports at once
    - [ ] Warn user about template integrity
    - [ ] [Update UI to make use of enriched responses](https://github.com/kimchi-project/kimchi/issues/17)                           
    - [ ] Restructure host tab
    - [ ] Responsive design