## Q: Howto connect two interfaces to the same network segment with each interface using DHCPv4

On Linux, an IP address belongs to the host, not to an interface and the kernel (by default):
  - Chooses always first equivalent/conflicting (same metric and tos) route matching a destination when sending packets. That is, only the first interfaces (in the routing table) is used for outgoing packets.
  - Answers ARP requests for all IP addresses on all interfaces, causing so called ARP-Flux, where the IP address is re-associated with the MAC address of the interface where the request arrived, so the MAC address of an IP changes even in packets of the same TCP connection.

#### Problem:
 * By default the metric of each received route via DHCPv4 will have the same (default) metric (and tos) and the kernel will reject adding further equivalent/conflicting routes via another interfaces (only the kernel itself can add such routes):
    ```sh
    # ip link set up eth11
    # ip link set up eth12
    # ip addr add 192.168.0.11/24 dev eth11 
    # ip addr add 192.168.0.12/24 dev eth12 
    # ip route add default via 192.168.0.1 dev eth11 
    # ip route add default via 192.168.0.1 dev eth12 
    RTNETLINK answers: File exists
    # ip route show | egrep "eth11|eth12"
    default via 192.168.0.1 dev eth11
    192.168.0.0/24 dev eth11 proto kernel scope link src 192.168.0.11
    192.168.0.0/24 dev eth12 proto kernel scope link src 192.168.0.12
    ```
 * If the interfaces that appears first in the routing table looses carrier, the Linux kernel will mark the corresponding routes as `linkdown`, but continue use the route. This has the effect that outgoing packages are dropped.
    ```sh
    # ip route show | egrep "eth11|eth12"
    default via 192.168.0.1 dev eth11 proto dhcp linkdown
    192.168.0.0/24 dev eth11 proto kernel scope link src 192.168.0.11 linkdown
    192.168.0.0/24 dev eth12 proto kernel scope link src 192.168.0.12
    ```
 * The host responds to ARP requests from both interfaces, also for the IP on the interface without carrier.

#### Solutions:

Preferred solution is to use a Bond or Team:

##### 1) Bond:

Bonding in mode `active-backup`, `balance-alb`, `balance-tlb` do not require any switch configuration:
  ```sh
  # cat ifcfg-bond0
  STARTMODE='auto'
  BOOTPROTO='dhcp4'
  BONDING_MASTER='yes'
  BONDING_SLAVE_0='eth11'
  BONDING_SLAVE_1='eth12'
  BONDING_MODULE_OPTS='mode=active-backup miimon=100'
```
See `man 5 ifcfg-bonding` and also https://www.kernel.org/doc/html/latest/networking/bonding.html ([5. Switch Configuration](https://www.kernel.org/doc/html/latest/networking/bonding.html#switch-configuration))

##### 2) Team:
  ```sh
  # cat ifcfg-team0
  STARTMODE='auto'
  BOOTPROTO='dhcp4'
  TEAM_RUNNER="activebackup"
  TEAM_LW_NAME="ethtool"
  TEAM_PORT_DEVICE_1="eth11"
  TEAM_PORT_DEVICE_2="eth12"
  ```
See `man 5 ifcfg-team`.

##### 3) Metric and ARP/sysctl configuration

We assume we have two interface `eth0` and `eth1`, both configured using DHCPv4:
```
STARTMODE=auto
BOOTPROTO=dhcp4
```

1) We need to set a metric for received routes.

Configure different DHCPv4 metrics the interfaces:
```
# cat ifcfg-eth0
STARTMODE=auto
BOOTPROTO=dhcp4
DHCLIENT_ROUTE_PRIORITY=100
```
```
# cat ifcfg-eth1
STARTMODE=auto
BOOTPROTO=dhcp4
DHCLIENT_ROUTE_PRIORITY=100
```

2) Configure the Linux host using sysctl.

- arp_filter - BOOLEAN
  - **`1`** - Allows you to have multiple network interfaces on the same subnet
  - **`0`** - _(default)_ The kernel can respond to arp requests with addresses from other interfaces.
- arp_announce - INTEGER
  - **`0`** - _(default)_ Use any local address, configured on any interface
  - **`1`** - Try to avoid local addresses that are not in the target's subnet for this interface.
  - **`2`** - Always use the best local address for this target.

See https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html for complete documentation.

```
for ifc in eth0 eth1 do
  # Ignore routes which have the linkdown flag
  echo "net.ipv4.conf.$ifc.ignore_routes_with_linkdown=1" >> /etc/sysctl.d/50-shared-net.conf
  
  # Reply only if the target IP address is local address configured and sender IP address is on the same subnet
  echo "net.ipv4.conf.$ifc.arp_ignore=2" >> /etc/sysctl.d/50-shared-net.conf
  
  # Always use the best local address for this target
  echo "net.ipv4.conf.$ifc.arp_announce=2" >> /etc/sysctl.d/50-shared-net.conf
  
  # Some os use rp_filter=1 by default, in this situation we recommend `0`
  echo "net.ipv4.conf.$ifc.rp_filter=0" >> /etc/sysctl.d/50-shared-net.conf
done
```

3) Load new configuration:
```
sysctl --load /etc/sysctl.d/50-shared-net.conf
wicked ifup eth0 eth1
```

