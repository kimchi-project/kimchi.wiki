a host monitoring tab that would include networking stats on a per interface basis.
We would also want to monitor host CPU utilization, memory consumption. IO throughput, disk space, etc/
These would be the vital statistics for the host.

### TODO
#### Host reboot[R1.1S1]

#### SOS report [R1.1S1]

#### CPU utilization[R1.1S1]

#### memory consumption[R1.1S1]

#### IO throughput[R1.1S1]
**GET** **URI:** /host/Stats    
* stats: host statistics:    
    * io_throughput: Expresses the total IO throughput across all disks (kb/s).   
        * read: Expresses the total IO throughputfor for writes
                across all disks (kb/s).        
        * write: Expresses the total IO throughputfor for reads
                 across all disks (kb/s).      
    * net_throughput: Expresses total network throughput for all interfaces.     
         * sent: Expresses total network throughput for writes
                 across all interfaces (kb/s).     
         * recv: Expresses total network throughput for reads
                 across all interfaces (kb/s). 

we can get **disk IO** and **networkIO** easily by [psutil](http://code.google.com/p/psutil/)      
**network IO**  
we can get summary nics io by psutil       
> \>>> psutil.net_io_counters()    
　iostat(bytes_sent=34891724, bytes_recv=132579345, packets_sent=208953, packets_recv=239313)    
> \>>>    

or 
> $ cat /proc/net/dev    
>　Inter-|Receive　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　|  Transmit    
>　 face |bytes　　packets　errs　drop　fifo　frame　compressed　multicast　　|bytes　　packets　errs　drop　fifo　colls　carrier　compressed     
>　lo: 　4981709　15488　　0　　0　　0　　　0　　　　0　　　　　　0　　　4981709　15488　　0　　　0　　0    　 　0　　　　0　　　　0     
>　em1: 　　0　　　0　　　0　　0　　0　　　0　　　　0　　　　　　0　　　　　　0　　　　0　　0　　　0　　0    　 　0　　　　0　　　　0  
> 

we can get per nic by psutil
> \>>> psutil.net_io_counters(pernic=True)    
　{'lo': iostat(bytes_sent=799953745, bytes_recv=799953745, packets_sent=453698, packets_recv=453698, errin=0, errout=0, dropin=0, dropout=0),     
　'eth0': iostat(bytes_sent=734324837, bytes_recv=4163935363, packets_sent=3605828, packets_recv=4096685, errin=0, errout=0, dropin=0, dropout=0)}    
> \>>>    

   
**disk IO**
> \>>> psutil.disk_partitions()  
>　[partition(device='/dev/sda1', mountpoint='/', fstype='ext4'),  
>　partition(device='/dev/sda2', mountpoint='/home', fstype='ext4')]  
> \>>>  
> \>>> psutil.disk_io_counters()  
> iostat(read_count=719566, write_count=1082197, read_bytes=18626220032,   
> 　　　　write_bytes=24081764352, read_time=5023392, write_time=63199568)  
> \>>>     

or     
> 　$ cat /proc/diskstats    
> 　　8　　　　0 sda 116151 1 3507024 1152534 236849 0 14401528 5729817 0 2911888 6882314    
> 　11　　　　　0 sr0 0 0 0 0 0 0 0 0 0 0 0     
> 　253　　　　0 dm-0 108586 27875 3446496 1701927 206445 174942 14401528 7116557 0 2871711 8879487     


#### disk space[R1.1S1]
> \>>> psutil.disk_usage('/')  
> 　usage(total=21378641920, used=4809781248, free=15482871808, percent=22.5)  

#### host information[R1.1S1]
There are several ways to get host infos, dmidecode, cat from /proc, or libvirt API.  
kimchi will support these information:
* memory size
    * Use psutil to get memory size
* cpu manufacturer
    * get cpu manufacturer by libvirt API 
    * `$ cat /proc/cpuinfo | grep 'model name' | cut -f2 -d: |uniq -c`
* OS distribution
    * by [platform](http://docs.python.org/3/library/platform.html) 
    * `$ head -n 1 /etc/issue`
    * `$ lsb_release -a`

* OS vendor   
    Not sure it is necessary to get the OS vendor, as common sense, user will
    knows the vendor if he get the os distribution.    
    have not find a good way to find OS vendor.
    Maybe we can make a distribution and vendor map in the patch.
    


