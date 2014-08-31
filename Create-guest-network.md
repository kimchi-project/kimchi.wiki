[libvirt network](http://libvirt.org/formatnetwork.html)　　　　　       
**Kimchi will support 3 kinds of network.**  

1. **Private Virtual Network (Isolated network)**:     
The VM will be connected to a new or existing private LAN and will only
be able to communicate with other VMs on that same network. 
The VMs attached to it can not be reached by the systems outside of this network and vice versa.  
2. **Masqueraded Virtual Network (Outside-reach Network)**:   
The VM will have internet access via the host but other computers will
not be able to connect to the VM.
We can setup a NAT network for this Masqueraded Virtual Network.

3. **Aggregated Public Network (In-outside reach network)**:   
The VM will join one of the host's networks.  It will be seen as a peer
on that network and it may offer network services such as HTTP or SSH.   
we will support both Linux bridge or macvtap bridge for Aggregated Public Network  

### Pros and Cons between the Linux bridge and macvtap bridge. 
#### Pros of macvtap
1. macvtap is lightweight and doesn't require any extra configuration on host.    
2. macvtap could achieve better performance after it supports mac-programming,  which can avoid running promiscuous mode.   
This work is done in latest QEMU code, but still not supported by libvirt. Considering it's far to get support on the platforms which Kimchi supports,  so this item doesn't value much.  
3.  vhost+macvtap is a good solution for sriov support because it make live migration simpler and remove the restriction of pinning all guest memory.  
4.  macvtap can make the network traffic in VMs visible on the external switch if it has VEPA support. It's not very popular now.   

#### Cons of macvtap  
1.  The biggest problem of macvtap is that without the VEPA support on external switch, the host can't communicate with VMs running on that host.   
 The restriction exists in its implementation in kernel.   
[libvirt support 2 solutions](http://wiki.libvirt.org/page/Guest_can_reach_outside_network,_but_can%27t_reach_host_%28macvtap%29)  
    * Create a separate macvtap interface for host use.   
    It requires Kimchi check and to create the macvlan interface every time the server starts, because it doesn't have a persistent configuration for the macvlan interface. Obviously, it's not a clean resolution.   
    * Create an extra isolated network, and give each guest a second interface that is connected to this network.   
    It's clean from the perspective of implementation. But it could cause confusion for users since it has to be accessed via an internal IP address on the Kimchi host.   

#### pros of Linux bridge  
1. If bond/vlan support is considered in near future Kimchi development plan. If yes, definitely Linux bridge.

#### cons of Linux bridge  
1. The only drawback of Linux bridge is that we need to create and configure the bridge before creating the vm network.  
This work can be done by the libvirt's host interface management API, which also supports vlan and bond interfaces. It supports Fedora/RHEL, Debian/Ubuntu and SUSE. But on older distros, there could be a conflict
with NetworkManager.  
 
#### Conclusion
The only disadvantage of bridged networking that I can see is the difficulty of setting up the bridge.  But if the host happens to have a bridge already, then we could very easily use it for VM interfaces.   
Or, the combination of macvtap and isolated network is good. It's based on the assumption there's much network communication between the Kimchi host and guest. VMs running on desktop are configured with NAT network, and VMs running on server are configured with bridge network. So the access to VMs from the Kimchi host could be avoided.  

We should enable in our design the ability to use a bridge when implementing the "bridged" network type according the the following rule:    
   For both macvtap bridge and Linux bridge, we should expose all the physical interfaces to the user, and let users choose one of them to set up bridged or as macvtap.  
* If an ethernet device is selected, then macvtap will be used automatically.     
* If a bridged device is selected, then the bridge will be used as-is.  

### TODO(in backend)
#### Basic Network API (R1.1S2)
* create: Create a new Network
* list-all: Retrieve a summarized list of all defined Networks
* get: Retrieve the full description of a Network
* delete: Remove the Network
* activate: Activate an inactive Network
* deactivate: Deactivate an active Network
* autostart: Set Network autostart on boot
* autostop: Set Network never autostart on boot

#### Basic host interface API(R1.1S1) 
* list-all: Retrieve a summarized list of all available interfaces.   
* get: Retrieve the full description of a interface
    * name: the name of the interface
    * type: vlan, bond, ethernet or bridge
    * status: up/down or active/inactive 
    * mac: ?
    * ip:  ?

get the interface manually    

    $ ip link show    
    $ ifconfig    
    $ sudo virsh iface-list --all    
    $ ls /sys/class/net/    
    $ sudo virsh nodedev-list --cap net
  
#### Basic bridge API[TBD Support]   
* list-all: Retrieve a summarized list of all bridge interfaces.    
* create: Create a bridge on an physical available interfaces.   
* delete: Delete a bridge.

A bridge can be create as follow:
>        br --------------------- nic
>
>        br  --- v  ------------- nic
>                               /
>        br2 --- v2 ------------
>
>        br ----------- bond --- nic1
>                            \
>                             -- nic2
>
>        br  --- v  --- bond --- nic1
>                     /      \
>        br2 --- v2 --        -- nic2
  
##### support linux vlan bridge (DONE)   
Create a interface network XML.  
kimchi-em1-1.xml   
  
    <interface type='bridge' name='br10'>
    　　<start mode='onboot'/>
    　　<bridge>
    　　　　<interface type='vlan' name='em1.10'>
    　　　　　<vlan tag='10'>
    　　　　　　<interface name='em1'/>
    　　　　　</vlan>
    　　　　</interface>
    　</bridge>
    </interface>  
  
    $ sudo virsh iface-define kimchi-em1-1.xml   
  
##### Create Linux bridge manually     
We can use several commands to create a Linux bridge before Kimchi support to create Linux bridge.         

        $ sudo virsh iface-bridge em1 kimchi-brg0  
        $ sudo brctl addbr kimchi-brg0;  sudo brctl addif kimchi-brg0 em1   
        $ sudo ip link add kimchi-brg0 type bridge;  ip link set dev em1 master kimchi-brg0  

#### Open vSwitch network
not sure will support it?    
[steps needed to create a basic and minimal Open vSwitch network to be used by a QEMU virtual machines(s) managed with libvirt.](http://wiki.gentoo.org/wiki/QEMU_with_Open_vSwitch_network)    

#### Get available network algorithms  
* Auto discover an available network Address when create a new network. For example: 192.168.1.0/24  
* list available network Address list when user want to edit their network.    
    
investigation is there a available python lib for this. otherwise we need to write it.   
[netaddr](http://pythonhosted.org/netaddr/) seems is ok for Kimchi. It support Unions, intersections and differences for network set.    

#### bond/vlan support  
This will allow us a future path for adding bonding and vlans at a later date.    
My opinion is that bonding is out of scope for Kimchi but vlans could be in-scope.   
user can use setup a vlan manually.    

    $ sudo ip link add link em1 name em1.10 type vlan id 10
    $ sudo vconfig add em1 10

user can setup a bond manually:    

    # echo +bond1 > /sys/class/net/bonding_masters
    # ifconfig bond1 up
    # echo +em1 > /sys/class/net/bond1/bonding/slaves
    # #or
    # ifenslave bond1 em1

#### Set a custom network for a template  
after the network API are finished, then we can set a custom network for a template.  
We should add a network attribute for template at the backend.  

### TODO(in UI)
#### verify the network address
1. the sub-net mask is right.
2. the ip should match the sub-net mask.
3. the network should be in private network(A, B or C class) 
 
#### Set a custom network for a template  
after the network API are finished, then we can set a custom network for a template.  
The UI should list all the networks, and let the USER to choose one of them  for their template. 

### INFO
#### create a network by virsh
* all virsh interface command    
>    $ sudo virsh help interface

* all virsh network command    
>    $ sudo virsh help network     
* list all interface create by libvirt     
>    $ sudo virsh iface-list --all    
> Name                 State      MAC Address    
> \--------------------------------------------    
> em1                  active     f0:de:f1:1e:12:6f    
> bond1                inactive    
> vb0                  inactive    

* create an bridge and attach an em1 to it    
> $ sudo virsh iface-bridge em1 kimchi-brg0   
> Created bridge kimchi-brg0 with attached device em1    


* start bridge
> $ sudo virsh iface-start kimchi-brg0    
> Interface kimchi-brg0 started

* get the metadata of bridge    
>    $ sudo virsh iface-dumpxml kimchi-brg0    
>\<interface type='bridge' name='kimchi-brg0'>    
> 　\<protocol family='ipv4'>    
> 　　\<ip address='192.168.1.114' prefix='24'/>    
> 　\</protocol>    
> 　\<protocol family='ipv6'>    
> 　　\<ip address='fe80::f2de:f1ff:fe1e:126f' prefix='64'/>    
> 　\</protocol>    
> 　\<bridge>    
> 　　\<interface type='ethernet' name='em1'>    
> 　　\</interface>    
> 　\</bridge>    
>\</interface>    

* create a network XML named as kimchinet.xml, and the content as follow:    
>\<network>    
> 　\<name>kimchi\</name>    
> 　\<forward mode='bridge'/>    
> 　\<bridge name='**kimchi-brg0**'/>    
>\</network>    

* create a network.
> $ sudo virsh net-define kimchinet.xml    
> Network kimchi defined from kimchinet.xml

* start this network
> $ sudo virsh net-start kimchi   
> Network kimchi started   

#### create a macvtap manully   
[info](http://virt.kernelnewbies.org/MacVTap)
##### Setting up macvtap
A macvtap interface is created an configured using the ip link command from iproute2, in the same way as we configure macvlan or veth interfaces.

**Example:**

    $ ip link add link eth1 name macvtap0 type macvtap
    $ ip link set macvtap0 address 1a:46:0b:ca:bc:7b up
    $ ip link show macvtap0
    12: macvtap0@eth1: <BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state UNKNOWN
    link/ether 1a:46:0b:ca:bc:7b brd ff:ff:ff:ff:ff:ff

At the same time a character device gets created by udev. Unless configured otherwise, udev names this device /dev/tapn, with n corresponding to the number of network interface index of the new macvtap endpoint, in the above example '12'. Unlike tun/tap, the character device only represents a single network interface, and we can give the ownership to a user or group that we want to be able to use the new tap. Configuring the mac address of the endpoint is important, because this address is used on the external network, the guest is not able to spoof or change that address and has to be configured with the same address.

##### QEMU on macvtap
QEMU as of 0.12 does not have direct support for macvtap, so we have to (ab)use the tun/tap configuration interface. To start a guest on the interface from the above example, we need to pass the device node as an open file descriptor to QEMU and tell it about the mac address. The scripts normally used for bridge configuration must be disabled. A bash redirect can be used to open the character device in read/write mode and pass it as file descriptor 3.

    qemu -net nic,model=virtio,addr=1a:46:0b:ca:bc:7b -net tap,fd=3 3<>/dev/tap11
   


##### create a vlan bridge manually  

* create a Kimchi vlan tagged network, you can get a bridge, like: kimchi-em1-1    
create a bridge network file.     
kimchi-em1-1.xml  
   
> \<interface type='bridge' name='kimchi-em1-1'>    
> 　　\<start mode='onboot'/>    
> 　　\<bridge>    
> 　　　　\<interface type='vlan' name='em1.1'>    
> 　　　　　\<vlan tag='1'>    
> 　　　　　　\<interface name='em1'/>    
> 　　　　　\</vlan>    
> 　　　　\</interface>    
> 　\</bridge>    
> \</interface>
>    
  
        $ sudo virsh iface-define kimchi-em1-1.xml     


* create a veth pair
  
        $ sudo ip link add veth0 type veth peer name veth1  
        $ sudo ip link add link veth1 name veth1.1 type vlan id 1
        $ sudo ip link add link veth0 name veth0.1 type vlan id 1
        $ sudo brctl addif kimchi-em1-1 veth0.1
        $
        $ sudo brctl addbr test2
        $ sudo ip link set dev test2 up
        $ sudo brctl addif test2 veth1.1
        $
        $ sudo tunctl
        $ sudo brctl addif test2 tap0
        $
        $ sudo qemu-kvm -hda xxx.img -net nic, -net tap,ifname=tap0,script=no
        $ ~

