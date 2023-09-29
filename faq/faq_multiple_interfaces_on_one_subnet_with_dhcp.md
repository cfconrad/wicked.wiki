## Q: Howto connect two interfaces to the same network segment with each interface using DHCPv4

On Linux, an IP address belongs to the host, not to an interface.

The Kernel behaves by default like:
  - Use the first equivalent/conflicting (same metric and tos) route matching a destination when sending packets. Only the first interface (in the routing table) is used for outgoing packets.
  - Answer ARP requests for all IP addresses on all interfaces, causing so called ARP-Flux. Thus the IP address is re-associated with the MAC address of the interface where the request arrived. With this the MAC address of an IP address can change even in packets of the same TCP connection.

### Problem:
 * By default the metric of each received route via DHCPv4 will have the same (default) metric (and tos) and the kernel will reject adding further equivalent/conflicting routes via another interfaces (only the kernel itself can add such routes):
    ```sh
    # ip link set up eth0
    # ip link set up eth1
    # ip addr add 192.168.0.11/24 dev eth0 
    # ip addr add 192.168.0.12/24 dev eth1 
    # ip route add default via 192.168.0.1 dev eth0 
    # ip route add default via 192.168.0.1 dev eth1 
    RTNETLINK answers: File exists
    # ip route show | egrep "eth0|eth1"
    default via 192.168.0.1 dev eth0
    192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.11
    192.168.0.0/24 dev eth1 proto kernel scope link src 192.168.0.12
    ```
 * If the interfaces that appears first in the routing table looses carrier, the Linux kernel will mark the corresponding routes as `linkdown`, but continue to use this route. It has the effect that outgoing packages are dropped.
    ```sh
    # ip route show | egrep "eth0|eth1"
    default via 192.168.0.1 dev eth0 proto dhcp linkdown
    192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.11 linkdown
    192.168.0.0/24 dev eth1 proto kernel scope link src 192.168.0.12
    ```
 * The host responds to ARP requests from both interfaces, also for the IP on the interface without carrier.

### Solutions:

Three solutions are mentioned here, the recommended solutions are **Bond** or **Team**:

##### 1) Bond:

 * Bonding in mode `active-backup`, `balance-alb`, `balance-tlb` do not require any switch configuration:
    ```sh
    # cat ifcfg-bond0
    STARTMODE='auto'
    BOOTPROTO='dhcp4'
    BONDING_MASTER='yes'
    BONDING_SLAVE_0='eth0'
    BONDING_SLAVE_1='eth1'
    BONDING_MODULE_OPTS='mode=active-backup miimon=100'
    ```
    See `man 5 ifcfg-bonding` and also [Bonding/Switch Configuration](https://www.kernel.org/doc/html/latest/networking/bonding.html#switch-configuration)

##### 2) Team:
 * Team using `activebackup` runner.
    ```sh
    # cat ifcfg-team0
    STARTMODE='auto'
    BOOTPROTO='dhcp4'
    TEAM_RUNNER="activebackup"
    TEAM_LW_NAME="ethtool"
    TEAM_PORT_DEVICE_1="eth0"
    TEAM_PORT_DEVICE_2="eth1"
    ```
    See `man 5 ifcfg-team`. See https://www.kernel.org/doc/html/latest/networking/team.html for more info.

##### 3) Metric and ARP/sysctl configuration

 * Configure different DHCPv4 metrics for each interfaces:
    ```sh
    # cat ifcfg-eth0
    STARTMODE=auto
    BOOTPROTO=dhcp4
    DHCLIENT_ROUTE_PRIORITY=100
    ```
 
    ```sh
    # cat ifcfg-eth1
    STARTMODE=auto
    BOOTPROTO=dhcp4
    DHCLIENT_ROUTE_PRIORITY=100
    ```

 * Configure the Linux host using sysctl. See https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html for complete documentation.
    ```sh
    # cat /etc/sysctl.d/50-shared-net.conf
 
    # Ignore routes which have the linkdown flag
    net.ipv4.conf.eth0.ignore_routes_with_linkdown=1
    net.ipv4.conf.eth1.ignore_routes_with_linkdown=1
    
    # Reply only if the target IP address is local address 
    # configured and sender IP address is on the same subnet
    net.ipv4.conf.eth0.arp_ignore=2
    net.ipv4.conf.eth1.arp_ignore=2
    
    # Always use the best local address for this target
    net.ipv4.conf.eth0.arp_announce=2
    net.ipv4.conf.eth1.arp_announce=2
    
    # Some os use rp_filter=1 by default, in this situation we recommend `0`
    net.ipv4.conf.eth0.rp_filter=0
    net.ipv4.conf.eth1.rp_filter=0
    ```

 * Load new configuration
    ```sh
    sysctl --load /etc/sysctl.d/50-shared-net.conf
    wicked ifup eth0 eth1
    ```

