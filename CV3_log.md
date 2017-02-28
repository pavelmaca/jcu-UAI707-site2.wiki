```
S2(config)#int range f0/19-24
S2(config-if-range)#switchport mode trunk // mezi switchy

S2(config)#int range f0/21-22
S2(config-if-range)#channel-group 2 mode ?
  active     Enable LACP unconditionally
  auto       Enable PAgP only if a PAgP device is detected
  desirable  Enable PAgP unconditionally
  on         Enable Etherchannel only
  passive    Enable LACP only if a LACP device is detected

S2(config-if-range)#channel-group 2 mode active

// seznam port channelu a porty, které do nich patrí

S2(config-if-range)# do show ether sum
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator

        M - not in use, minimum links not met
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Fa0/23(P)   Fa0/24(P)
2      Po2(SU)         LACP      Fa0/21(P)   Fa0/22(P)
3      Po3(SU)         LACP      Fa0/19(P)   Fa0/20(P)
```