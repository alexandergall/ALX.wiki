## Advantech

### FWA-3230A

[[Data sheet|/datasheets/FWA-3230A.pdf]]

#### Front panel port layout

   * 2xGE Intel I210 on BMC
     * Mgmt0: access to BMC/IPMI. This port is bridged to the main board
     * Mgmt1: no access to BMC/IPMI. This port is bridged to the main board
   * 6xGE Intel I210 on-board NICs, labeled 1 through 6
   * 2xPCIe 3.0 x8 mezzanine slots

##### PCI address assignments

GE Ports

|Label | PCI     | Linux name | 
|:----:|---------|:----------:|
|    1 | 07:00.0 | enp7s0     |
|    2 | 08:00.0 | enp8s0     |
|    3 | 09:00.0 | enp9s0     |
|    4 | 10:00.0 | enp10s0    |
|    5 | 11:00.0 | enp11s0    |
|    6 | 12:00.0 | enp12s0    |
|Mgmt0 | 13:00.0 | enp13s0    |
|Mgmt1 | 14:00.0 | enp14s0    |

In some models of the FWA-3230A, the addresses start at ```06:00.0```

The PCI address assignments for the mezzanine slots depend on the type of NIC. For a dual-port 10GE card in the first slot, the assignments are

|Label | PCI     | Linux name | 
|:----:|---------|:----------:|
| 1    | 03:00.0 | enp3s0f0   |
| 2    | 03:00.1 | enp4s0f1   |

The Linux interface names displayed in these tables are derived from the PCI address if the "predictable network interface names" feature is activated.

#### Management access

The BMC is only accessible through the port Mgmt0. By default, this port only performs IPv6 SLAAC, i.e, IPv4 is disabled. For the initial setup, one can proceed as follows.

##### Discover the link-local address of the BMC

   * Connect Mgmt0 back-to-back to a IPv6 host
   * From the host, ping the all-nodes address ```ff02::1```

     E.g. on Linux ```ping6 ff02::1%eth0``` (replacing ```eth0``` with the name of the proper interface). Read off the link-local address of the BMC
     ```
     $ ping6 ff02::1%eth0
     PING ff02::1%eth0(ff02::1) 56 data bytes
     64 bytes from fe80::213:a9ff:fe8c:7783: icmp_seq=1 ttl=64 time=0.060 ms
     64 bytes from fe80::20b:abff:feb4:adf0: icmp_seq=1 ttl=64 time=0.494 ms (DUP!)
     64 bytes from fe80::213:a9ff:fe8c:7783: icmp_seq=2 ttl=64 time=0.084 ms

     --- ff02::1%eth0 ping statistics ---
     2 packets transmitted, 2 received, +1 duplicates, 0% packet loss, time 999ms
     rtt min/avg/max/mdev = 0.060/0.212/0.494/0.199 ms
     ```
     In this case: ```fe80::20b:abff:feb4:adf0``` (the other address is the host itself).

##### Derive the global IPv6 address

The link-local address is unsuited to access the BMC either with a web browser (most browsers do not support link-local addresses) or through IPMI (the BMC IPMI server does not respond on the link-local address). The BMC must be connected to a IPv6 network that has SLAAC enabled. The global-scope IPv6 address that will be assigned to the interface is composed of the last 64 bits of the link-local address and the first 64 bits of the network prefix of the subnet. E.g. in this example, if the IPv6 subnet is ```2001:db8::/64```, the global-scope address of the BMC is ```2001:db8::20b:abff:feb4:adf0```.

##### Connect to the BMC

Default username/password is ```admin/admin```

   * ```ipmitool```

     ```
     ipmitool -H <ipv6-global-adress> -U admin -P admin -I lanplus <IPMI command>
     ```
     For example, to start the IPMI shell:
     ```
     ipmitool -H <ipv6-global-adress> -U admin -P admin -I lanplus shell
     ```
   * Web browser: ```http://[<ipv6-global-address>]/```

##### BMC IP configuration

The default IPv6-only configuration can be changed to suit your needs, but note that enabling DHCP for IPv4 unconditionally disables IPv6 SLAAC. In that case, IPv6 can only be used either with static configuration or DHCPv6.

##### Access to the console

The console can be accessed either through the physical console port or the IPMI "Serial Over LAN" (SOL) feature. Console access is not possible through the BMC web-gui.

To access the console with SOL, set the baud rate to 115200 with the following commands:
```
ipmitool -H <dress> -U admin -P admin -I lanplus sol set non-volatile-bit-rate 115.2
ipmitool -H <adress> -U admin -P admin -I lanplus sol set volatile-bit-rate 115.2
```
This needs to be done only once. The console can then be accessed with
```
ipmitool -H <adress> -U admin -P admin -I lanplus sol activate
```
It may happen that the console doesn't show any activity. In that case, perform a cold reset of the BMC with
```
ipmitool -H <adress> -U admin -P admin -I lanplus mc reset cold
```  
##### Prepare PXE boot

   * Issue ```power reset``` via IPMI
   * Access the BIOS via SOL as described above
   * Advanced/Network Stack -> enable
   * Advanced/IPv6 PXE support -> disable
   * Save&Exit
   * Re-enter BIOS
   * Boot->Boot Option #1-> select interface to perform PXE on
   * Save&Exit

While the BIOS will cycle through all interfaces for booting, it will take a long time if a device at the end of the list is used. It is recommended to select the proper device as boot option #1.

At this point, the ALX software can be installed by proceeding according to the documentation.