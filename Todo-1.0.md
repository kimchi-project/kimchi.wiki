##Remaining

**Guests** 
 
1. (1)[Replace mock KPIs with something useful](https://github.com/kimchi-project/kimchi/issues/12)
    * (Aline - complete) REST API to supply the metrics
        * [PATCH 0/3 V3] Kimchi statistics
    * (Aline - complete) Update guests to show only valid KPIs
        * [PATCH 0/3 V3] Kimchi statistics
1.  (5)(HLW) Add a List view for more economical use of screen real estate   
    * (MNZ - complete) Fix bug:119 Action will be closed after refresh each 5 s


**Templates**  

1. (5)Create with streamed Internet ISO by selecting distro/version
    * (Aline - completed) Capabilities detection
        * [PATCH V5] Capabilities detection
    * (Aline) ISO Streaming
        * [PATCH 0/2 V6] ISO streaming
    * (Royce) [File-based template storage](https://github.com/kimchi-project/kimchi/issues/115)
    * (Sheldon) API to list known iso templates
        * [PATCH V2 0/5] support distros 
    * (XD) UI to create a template from a known network iso
        * [PATCH] Create templates by shallow scan and os_distro&os_version
    * (XD) UI to create a template from a user provided URL. (Committed, but not sensitive to underlying support)
1. Local ISO discovery
    * (1)(Royce - completed) Shallow scan
        * [PATCHv10 0/7] shallow scan support
    * (4)(Royce) Deep scan
        * [RFC][PATCH 0/7] Deep scan support
    * (1)(XD - completed) Update template creation flow to initiate the scans, giving the user a choice of the discovered ISOs
        * [PATCH] Create templates by shallow scan and os_distro&os_version
    * (1)(XD) Streamline template creation flows
1. (5)Template update 
    * (XD - completed) Update UI to use the PUT update, rather than DELETE, POST
        * [PATCH v2 0/3] Complete Support for Template Editing
1. (2)Set a custom pool for a template
    * Depends on Storage Pool Creation
    * (XD) Allow a user editing a template to specify a custom storage pool
1. (4)Set a custom virtual network for a template
    * Depends on virtual network creation
    * (XD) Allow a user editing a template to specify a network


**Framework**  

1. [SSL](https://github.com/kimchi-project/kimchi/issues/50)
    * (AL - complete) [PATCH 0/3 v4] SSL Support
1. (3)[Improved error feedback](https://github.com/kimchi-project/kimchi/issues/17)
    * (Royce - complete) Enrich error responses 
    * (HLW) Update UI to make use of enriched responses
        * [PATCH] Issue #17: The messageField Should Show More Failed Info
1. (1)[Authentication](https://github.com/kimchi-project/kimchi/issues/45)
    * (AL,HLW - complete) Use CherryPy sessions to keep up with users who are authenticated
        * [RFC PATCH v5 0/4] Enable Authentication
    * (Sheldon - complete) Authenticate uid/pwd with PAM to ensure that the user has valid uid/pwd and is an Administrator
1. (2)[Language selection](https://github.com/kimchi-project/kimchi/issues/26)
    * Depends on Authentication
    * (hlw - Complete) Add languange selector to login screen, set in session, update i18 to be sensitive to session setting
        * [PATCH v3] UI: Enable Language Selection
1. [static content caching](https://github.com/kimchi-project/kimchi/issues/70)
    * (Sheldon - complete) 


**Storage**  

1. (2)Basic Storage Pool Management UI (List, Create, Delete)
    * (Bing Bu - complete) REST API to manage storage pools
        * [PATCH v4 0/4] Update storagepool: add refresh action,get vol numbers and available space of a pool
    * (MNZ - complete) UI to list storage pools
    * (MNZ - complete) UI to stop/start storage pools
    * (MNZ - complete) UI to create storage pool
    * (MNZ - complete) UI to delete storage pool
        * [PATCH V6 RFC 0/5] UI:[Storage support]Add the implementation of the storage UI
1. (3)Basic Storage Volume Management UI (List)
    * (Bing Bu - complete) REST API to manage storage volumes
    * (MNZ - complete) UI to see volumes in a pool
        * Code co-mingled with pool patches listed above


**Network**  

1. (4)Create guest network
    * (YXH) Private or Physical network: NAT or bridged 
    * (Sheldon) REST API for GET, POST, PUT 
        * [PATCH 0/6] support network