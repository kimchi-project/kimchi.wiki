##Remaining

**Guests** 
 
1. (1)[Replace mock KPIs with something useful](https://github.com/kimchi-project/kimchi/issues/12)
    * (Aline - complete) REST API to supply the metrics
    * (Aline - complete) Update guests to show only valid KPIs
    * (MNZ - complete) Fix bug:119 Action will be closed after refresh each 5 s

**Templates**  

1. (Royce - complete) [File-based template storage](https://github.com/kimchi-project/kimchi/issues/115)
1. (Aline - completed) Capabilities detection
1. Local ISO discovery
    * (1)(Royce - completed) Shallow scan
    * (1)(XD - completed) Update template creation flow to initiate the scans, giving the user a choice of the discovered ISOs
    * (1)(XD - completed) Streamline template creation flows
1. (5)Template update 
    * (XD - completed) Update UI to use the PUT update, rather than DELETE, POST


**Framework**  

1. [SSL](https://github.com/kimchi-project/kimchi/issues/50)
    * (AL - complete) [PATCH 0/3 v4] SSL Support
1. (3)[Improved error feedback](https://github.com/kimchi-project/kimchi/issues/17)
    * (Royce - complete) Enrich error responses 
1. (1)[Authentication](https://github.com/kimchi-project/kimchi/issues/45)
    * (AL,HLW - complete) Use CherryPy sessions to keep up with users who are authenticated
    * (Sheldon - complete) Authenticate uid/pwd with PAM to ensure that the user has valid uid/pwd and is an Administrator
1. (2)[Language selection](https://github.com/kimchi-project/kimchi/issues/26)
    * Depends on Authentication
    * (hlw - Complete) Add languange selector to login screen, set in session, update i18 to be sensitive to session setting
1. [static content caching](https://github.com/kimchi-project/kimchi/issues/70)
    * (Sheldon - complete) 


**Storage**  

1. (2)Basic Storage Pool Management UI (List, Create, Delete)
    * (Bing Bu - complete) REST API to manage storage pools
    * (MNZ - complete) UI to list storage pools
    * (MNZ - complete) UI to stop/start storage pools
    * (MNZ - complete) UI to create storage pool
    * (MNZ - complete) UI to delete storage pool
1. (3)Basic Storage Volume Management UI (List)
    * (Bing Bu - complete) REST API to manage storage volumes
    * (MNZ - complete) UI to see volumes in a pool
        * Code co-mingled with pool patches listed above

