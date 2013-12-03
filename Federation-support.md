We need a way to federate Kimchi servers less than 10 into a single web page.  And the administrator can be redirected to another Kimchi server from the Kimchi web page.

I) federation is a way for a user to be redirected to another Kimchi host from one host

II) Any federation management need intervention by the user

III) There is only one federation for the hosts.  When a host is added into the federation, all of the hosts in the federation should know the federation update and update its database.  All of the database in the hosts of the federation should have consistent view of hosts in the federation.
 
IV) Some operations can be done across the peers like [live migrations](https://github.com/kimchi-project/kimchi/wiki/Live-migration). 