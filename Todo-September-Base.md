##Remaining

**Guests** 
 
1. [Replace mock KPIs with something useful](https://github.com/kimchi-project/kimchi/issues/12)
    * (Aline) REST API to supply the metrics
    * (HLW) Update guests to show only valid KPIs
1.  (HLW) Add a List view for more economical use of screen real estate   
   
**Templates**  

1. Create with streamed Internet ISO by selecting distro/version
    * Need to check with Anthony if upstream qemu can support this and how to detect support.
    * (Aline) Expose if host QEMU supports streaming
    * (Royce) Expose known distros via REST API
    * (XD) Update tempates UI to allow the user to select 
1. Local ISO discovery
    * (Royce) Shallow scan
    * (Royce) Deep scan
    * (XD) Update template creation flow to initiate the scans, giving the user a choice of the discovered ISOs
1. Template update 
    * (XD) Update UI to use the PUT update, rather than DELETE, POST
1. Set a custom pool for a template
    * Depends on Storage Pool Creation
    * (XD) Allow a user editing a template to specify a custom storage pool
1. Set a custom virtual network for a template
    * Depends on virtual network creation
    * (XD) Allow a user editing a template to specify a network

    
**Framework**  

1. [SSL](https://github.com/kimchi-project/kimchi/issues/50)
    * (AL) Pending review and merge
1. [Improved error feedback](https://github.com/kimchi-project/kimchi/issues/17)
    * (Royce - complete) Enrich error responses 
    * (HLW) Update UI to make use of enriched responses
1. [Authentication](https://github.com/kimchi-project/kimchi/issues/45)
    * (AL) Use CherryPy sessions to keep up with users who are authenticated
    * (Sheldon) Authenticate uid/pwd with PAM to ensure that the user has valid uid/pwd and is an Administrator
1. [Language selection](https://github.com/kimchi-project/kimchi/issues/26)
    * Depends on Authentication
    * (hlw) Add languange selector to login screen, set in session, update i18 to be sensitive to session setting
1. [static content caching](https://github.com/kimchi-project/kimchi/issues/70)
    * (Sheldon) Pending review and merge


**Storage**  

1. Basic Storage Pool Management UI (List, Create, Delete)
    * (Bing Bu) REST API to manage storage pools
    * (MNZ) UI to list storage pools
    * (MNZ) UI to stop/start storage pools
    * (MNZ) UI to create storage pool
    * (MNZ) UI to delete storage pool
1. Basic Storage Volume Management UI (List, Delete)
    * (Bing Bu) REST API to manage storage volumes
    * (MNZ) UI to see volumes in a pool

**Network**  

1. Create guest network
    * (YXH) Private or Physical network: NAT or bridged 
    * (Sheldon) REST API for GET, POST, PUT 