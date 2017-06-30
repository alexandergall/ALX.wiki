## Advantech

### FWA-3230A

[[Data sheet|/datasheets/FWA-3230A.pdf]]

#### Front panel port layout

   * 2xGE Intel I210 on BMC
     * Mgmt0: access to BMC/IPMI. This port is bridged to the main board
     * Mgmt1: no access to BMC/IPMI. This port is bridged to the main board
   * 6xGE Intel I210 on-board NICs, labeled 1 through 6
   * 2xPCIe 3.0 x8 mezzanine slots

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

     ```ipmitool -H <ipv6-global-adress> -U admin -P admin -I lanplus sol set non-volatile-bit-rate 115.2```
     ```ipmitool -H <ipv6-global-adress> -U admin -P admin -I lanplus sol set volatile-bit-rate 115.2```

     Access serial console (SOL, Serial Over LAN)
     ```ipmitool -H <ipv6-global-adress> -U admin -P admin -I lanplus sol activate```

     IPMI shell
     ```ipmitool -H <ipv6-global-address> -U admin -P admin -I lanplus shell```

   * Web brwoser: ```http://[<ipv6-global-address>]/```

NOTE: enabling DHCP for IPv4 unconditionally disables IPv6 SLAAC. The only dual-stack option is to use DHCP for IPv6 as well.

##### Prepare PXE boot

   * Issue ```power reset``` via IPMI
   * Access the BIOS via SOL as described above
   * Advanced/Network Stack -> enable
   * Advanced/IPv6 PXE support -> disable
