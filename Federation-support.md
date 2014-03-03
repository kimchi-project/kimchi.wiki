Federation here means that we have a mechanism to consolidate the management/interaction of some small number of nodes (say 10) onto a single pane of glass, and interact with those servers in some common way.  We should try and accomplish with KISS principles; we are nopt trying to become a full scale management system, with lots of filters and representations, and sorts, etc.. The actual interaction still comes down to interacting with the end node via REST.   One option is that each host is on a tab. and no consolidation is done.  Other option may be sections on a page.  Design still TBD. 

I) federation is a way for a user to be redirected to another Kimchi host from one host

II) Any federation management need intervention by the user

III) There is only one federation for the hosts. [ When a host is added into the federation, all of the hosts in the federation should know the federation update and update its database.  All of the database in the hosts of the federation should have consistent view of hosts in the federation.]
Not clear that we need this level of sophistication.  When the host list is updated at any node, it can send informational msg to the other known hosts about it's view of the world.. but I don'tthink we need to worry about maintaining consistent view amongst the nodes...
 
IV) Some operations can be done across the peers like [live migrations](https://github.com/kimchi-project/kimchi/wiki/Live-migration). 