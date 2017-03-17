```
S2#clock set ?
  hh:mm:ss  Current Time

S2#clock set 13:51:00 14 March 2017
*Mar 14 13:51:00.000: %SYS-6-CLOCKUPDATE: System clock has been updated from 01:19:32 UTC Mon Mar 1 1993 to 13:51:00 UTC Tue Mar 14 2017, configured from console by console.



S2(config)#logging host 10.12.1.0
S2(config)#logging trap 5

S2(config)#logging origin-id ?
  hostname  Use origin hostname as ID
  ip        Use origin IP address as ID
  ipv6      Use origin IPv6 address as ID
  string    Define a unique text string as ID
  <cr>


// každá zpráva zašne s hostname switche
S2(config)#logging origin-id hostname



Routování na úrovni L2
- cache pamět switche se rozdělí pomocí template na vě části (jedna bude pro switching a druhá pro routing)
- na globální úrovni se muí zapnout směrování
- snižuje se možnost switchování (nehodí se na switche s hodně klieny)


S2#sh sdm prefer
 The current template is "default" template.
 The selected template optimizes the resources in
 the switch to support this level of features for
 0 routed interfaces and 255 VLANs.

  number of unicast mac addresses:                  8K
  number of IPv4 IGMP groups:                       0.25K
  number of IPv4/MAC qos aces:                      0.125k
  number of IPv4/MAC security aces:                 0.375k
  
S2(config)#sdm prefer lanbase-routing
Changes to the running SDM preferences have been stored, but cannot take effect
until the next reload.
Use 'show sdm prefer' to see what SDM preference is currently active.


// uložení běžící konfigurace do tartvací paměti
S2#write
Mar 14 14:21:38.187: %SYS-5-CONFIG_I: Configured from console by console
Building configuration...
[OK]
S2#reload


S2#sh sdm prefer
 The current template is "lanbase-routing" template.
 The selected template optimizes the resources in
 the switch to support this level of features for
 8 routed interfaces and 255 VLANs.

  number of unicast mac addresses:                  4K
  number of IPv4 IGMP groups + multicast routes:    0.25K
  number of IPv4 unicast routes:                    4.25K
    number of directly-connected IPv4 hosts:        4K
    number of indirect IPv4 routes:                 0.25K
  number of IPv4 policy based routing aces:         0
  number of IPv4/MAC qos aces:                      0.125k
  number of IPv4/MAC security aces:                 0.375k

// vytvoření routovací tabulky
S2(config)#ip routing


// rouovací tabulka na switchy
S2(config)#do sh ip route
Codes: C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/16 is subnetted, 3 subnets
C       10.12.0.0 is directly connected, Vlan123
C       10.45.0.0 is directly connected, Vlan456
C       10.78.0.0 is directly connected, Vlan789


// na počítači je nutné nastavit výchozí bránu


//poznámka
u pingu se jako zdrojová adresa použije adresa ze tejné VLAN (u swtche, kde je více IP a vlan)

ping 10.12.1.0 source 10.45.1.0 (učně se zadá zdrojová IP adresa)
jinak nelze ověřit směrování

S2(config)#do ping 10.12.1.0 source 10.12.12.0

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.12.1.0, timeout is 2 seconds:
Packet sent with a source address of 10.12.12.0
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/4/9 ms
S2(config)#do ping 10.12.1.0 source 10.45.12.0

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.12.1.0, timeout is 2 seconds:
Packet sent with a source address of 10.45.12.0
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/5/17 ms
S2(config)#do ping 10.12.1.0 source 10.78.12.0

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.12.1.0, timeout is 2 seconds:
Packet sent with a source address of 10.78.12.0
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/5/9 ms



// zachytávání pingů na syslogu
S2(config)#logging trap 7
S2#debug ip icmp
```