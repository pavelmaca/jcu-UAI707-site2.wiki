```
% Please answer 'yes' or 'no'.
Would you like to enter the initial configuration dialog? [yes/no]:
% Please answer 'yes' or 'no'.
Would you like to enter the initial configuration dialog? [yes/no]:
% Please answer 'yes' or 'no'.
Would you like to enter the initial configuration dialog? [yes/no]: no
Switch>


Switch con0 is now available

Press RETURN to get started.


*Mar  1 00:12:18.658: %LINK-3-UPDOWN: Interface FastEthernet0/24, changed state to up
*Mar  1 00:12:19.665: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up
*Mar  1 00:12:46.685: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up
*Mar  1 00:13:14.610: %LINK-3-UPDOWN: Interface FastEthernet0/5, changed state to up
*Mar  1 00:13:15.617: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/5, changed state to up
*Mar  1 00:15:53.122: %LINK-3-UPDOWN: Interface FastEthernet0/6, changed state to up
*Mar  1 00:15:54.128: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/6, changed state to up
Switch>en
Switch#o sh ip nt br
       ^
% Invalid input detected at '^' marker.

Switch#do sh ip nt br
          ^
% Invalid input detected at '^' marker.

Switch#do sh ip int br
          ^
% Invalid input detected at '^' marker.

Switch#config
Configuring from terminal, memory, or network [terminal]?
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#do sh ip int br
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  up                    up
FastEthernet0/1        unassigned      YES unset  down                  down
FastEthernet0/2        unassigned      YES unset  down                  down
FastEthernet0/3        unassigned      YES unset  down                  down
FastEthernet0/4        unassigned      YES unset  down                  down
FastEthernet0/5        unassigned      YES unset  up                    up
FastEthernet0/6        unassigned      YES unset  up                    up
FastEthernet0/7        unassigned      YES unset  down                  down
FastEthernet0/8        unassigned      YES unset  down                  down
FastEthernet0/9        unassigned      YES unset  down                  down
FastEthernet0/10       unassigned      YES unset  down                  down
FastEthernet0/11       unassigned      YES unset  down                  down
FastEthernet0/12       unassigned      YES unset  down                  down
FastEthernet0/13       unassigned      YES unset  down                  down
FastEthernet0/14       unassigned      YES unset  down                  down
FastEthernet0/15       unassigned      YES unset  down                  down
FastEthernet0/16       unassigned      YES unset  down                  down
FastEthernet0/17       unassigned      YES unset  down                  down
FastEthernet0/18       unassigned      YES unset  down                  down
FastEthernet0/19       unassigned      YES unset  down                  down
FastEthernet0/20       unassigned      YES unset  down                  down
FastEthernet0/21       unassigned      YES unset  down                  down

Switch(config)#do sh ip int br
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  up                    up
FastEthernet0/1        unassigned      YES unset  down                  down
FastEthernet0/2        unassigned      YES unset  down                  down
FastEthernet0/3        unassigned      YES unset  down                  down
FastEthernet0/4        unassigned      YES unset  down                  down
FastEthernet0/5        unassigned      YES unset  up                    up
FastEthernet0/6        unassigned      YES unset  up                    up
FastEthernet0/7        unassigned      YES unset  down                  down
FastEthernet0/8        unassigned      YES unset  down                  down
FastEthernet0/9        unassigned      YES unset  down                  down
FastEthernet0/10       unassigned      YES unset  down                  down
FastEthernet0/11       unassigned      YES unset  down                  down
FastEthernet0/12       unassigned      YES unset  down                  down
FastEthernet0/13       unassigned      YES unset  down                  down
FastEthernet0/14       unassigned      YES unset  down                  down
FastEthernet0/15       unassigned      YES unset  down                  down
FastEthernet0/16       unassigned      YES unset  down                  down
FastEthernet0/17       unassigned      YES unset  down                  down
FastEthernet0/18       unassigned      YES unset  down                  down
FastEthernet0/19       unassigned      YES unset  down                  down
FastEthernet0/20       unassigned      YES unset  down                  down
FastEthernet0/21       unassigned      YES unset  down                  down
FastEthernet0/22       unassigned      YES unset  down                  down
FastEthernet0/23       unassigned      YES unset  down                  down
FastEthernet0/24       unassigned      YES unset  up                    up
GigabitEthernet0/1     unassigned      YES unset  down                  down
GigabitEthernet0/2     unassigned      YES unset  down                  down
Switch(config)#
Switch(config)#hos
% Incomplete command.

Switch(config)#host
% Incomplete command.

Switch(config)#
Switch#
*Mar  1 00:27:21.138: %SYS-5-CONFIG_I: Configured from console by console
Switch#conf
Configuring from terminal, memory, or network [terminal]?
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname S2
S2(config)#int range f0/5 - 6
S2(config-if-range)#swit
S2(config-if-range)#switchport mode acc
S2(config-if-range)#do sh int f0/5 swi
Name: Fa0/5
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: none
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk Native VLAN tagging: enabled
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk associations: none
Administrative private-vlan trunk mappings: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled
Capture VLANs Allowed: ALL

S2(config-if-range)#do sh int f0/i
sh int f0/i
          ^
% Invalid input detected at '^' marker.

S2(config-if-range)#do sh int f0/5
FastEthernet0/5 is up, line protocol is up (connected)
  Hardware is Fast Ethernet, address is 0023.ac50.a605 (bia 0023.ac50.a605)
  MTU 1500 bytes, BW 100000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s, media type is 10/100BaseTX
  input flow-control is off, output flow-control is unsupported
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 00:01:13, output 00:00:00, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 3000 bits/sec, 2 packets/sec
     306 packets input, 43861 bytes, 0 no buffer
     Received 274 broadcasts (181 multicasts)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 181 multicast, 0 pause input
     0 input packets with dribble condition detected
     2570 packets output, 499383 bytes, 0 underruns

S2(config-if-range)#do sh int f0/5 swi
Name: Fa0/5
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: none
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk Native VLAN tagging: enabled
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk associations: none
Administrative private-vlan trunk mappings: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled
Capture VLANs Allowed: ALL

Protected: false
Unknown unicast blocked: disabled
Unknown multicast blocked: disabled

S2(config-if-range)#[A
                    ^
% Invalid input detected at '^' marker.

S2(config-if-range)#swi
S2(config-if-range)#switchport mode
S2(config-if-range)#switchport mode ac
S2(config-if-range)#switchport mode access
S2(config-if-range)#do sh int f0/5 swi
Name: Fa0/5
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: none
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk Native VLAN tagging: enabled
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk associations: none
Administrative private-vlan trunk mappings: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled
Capture VLANs Allowed: ALL

Protected: false
Unknown unicast blocked: disabled
Unknown multicast blocked: disabled
Appliance trust: none
S2(config-if-range)#
S2(config-if-range)#
S2(config-if-range)#exit
S2(config)#swi
S2(config)#swi
S2(config)#switch
S2(config)#switchport acc
S2(config)#switchport access vlan 50
            ^
% Invalid input detected at '^' marker.

S2(config)#int f0/5
S2(config-if)#sw
S2(config-if)#switchport mo
S2(config-if)#switchport mode ac
S2(config-if)#switchport mode access
S2(config-if)#switchport mode access vla
S2(config-if)#switchport mode access vlan 50
                                     ^
% Invalid input detected at '^' marker.

S2(config-if)#switchport access vlan 50
% Access VLAN does not exist. Creating vlan 50
S2(config-if)#exit
S2(config)#int f0/6
S2(config-if)#switchport access vlan 60
% Access VLAN does not exist. Creating vlan 60
S2(config-if)#show vl
S2(config-if)#do show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Fa0/24, Gi0/1, Gi0/2
10   BLUE                             active
20   GREEN                            active
30   RED                              active
50   VLAN0050                         active    Fa0/5
60   VLAN0060                         active    Fa0/6
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
10   enet  100010     1500  -      -      -        -    -        0      0

S2(config-if)#vlan 50
S2(config-vlan)#name GREEN
VLAN #50 and #20 have an identical name: GREEN
S2(config-vlan)#no vlan 20
S2(config)#no vlan 10
S2(config)#no vlan 30
S2(config)#do show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Fa0/24, Gi0/1, Gi0/2
50   VLAN0050                         active    Fa0/5
60   VLAN0060                         active    Fa0/6
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
50   enet  100050     1500  -      -      -        -    -        0      0
60   enet  100060     1500  -      -      -        -    -        0      0
1002 fddi  101002     1500  -      -      -        -    -        0      0
1003 tr    101003     1500  -      -      -        -    -        0      0

S2(config)#vlan 50
S2(config-vlan)#name GREEN
S2(config-vlan)#exit
S2(config)#vlan 60
S2(config-vlan)#name BLUE
S2(config-vlan)#do show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Fa0/24, Gi0/1, Gi0/2
50   GREEN                            active    Fa0/5
60   VLAN0060                         active    Fa0/6
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
50   enet  100050     1500  -      -      -        -    -        0      0
60   enet  100060     1500  -      -      -        -    -        0      0
1002 fddi  101002     1500  -      -      -        -    -        0      0
1003 tr    101003     1500  -      -      -        -    -        0      0
1004 fdnet 101004     1500  -      -      -        ieee -        0      0

S2(config-vlan)#exit
S2(config)#vlan 60
S2(config-vlan)#name BLUE
S2(config-vlan)#exit
S2(config)#show vlan
             ^
% Invalid input detected at '^' marker.

S2(config)#do show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Fa0/24, Gi0/1, Gi0/2
50   GREEN                            active    Fa0/5
60   BLUE                             active    Fa0/6
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
50   enet  100050     1500  -      -      -        -    -        0      0
60   enet  100060     1500  -      -      -        -    -        0      0
1002 fddi  101002     1500  -      -      -        -    -        0      0
1003 tr    101003     1500  -      -      -        -    -        0      0
1004 fdnet 101004     1500  -      -      -        ieee -        0      0

S2(config)#int f0/24
S2(config-if)#
S2(config-if)#show int f0/24 swi
                ^
% Invalid input detected at '^' marker.

S2(config-if)#do show int f0/24 swi
Name: Fa0/24
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: none
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk Native VLAN tagging: enabled
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk associations: none
Administrative private-vlan trunk mappings: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled

S2(config-if)#swi
S2(config-if)#switchport mode
S2(config-if)#switchport mode tr
S2(config-if)#switchport mode trunk
S2(config-if)#switchport mode trunk
*Mar  1 00:40:15.365: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to down
*Mar  1 00:40:16.363: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, 
*Mar  1 00:40:19.391: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to updo show int f0/24 swi
Name: Fa0/24
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: none
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk Native VLAN tagging: enabled
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk associations: none
Administrative private-vlan trunk mappings: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled

S2(config-if)#do show int f0/5 swi
Name: Fa0/5
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 50 (GREEN)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: none
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk Native VLAN tagging: enabled
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk associations: none
Administrative private-vlan trunk mappings: none
Operational private-vlan: none
Trunking VLANs Enabled: ALL
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled
 --More--
*Mar  1 00:40:48.408: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed sta
S2(config-if)#exit
S2(config)#int vlan 50
S2(config-if)#
*Mar  1 00:41:48.235: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan50, changed state to up
S2(config-if)#ip add 192.168.50.102 255.255.255.0
S2(config-if)#int vlan 60
S2(config-if)#ip add 192.168.50.102 255.255.255.0
*Mar  1 00:42:20.649: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan60, changed stip add 192.168.60.102 255.255.255.0
S2(config-if)#do ip int br
S2(config-if)#do ip int br
ip int br
   ^
% Invalid input detected at '^' marker.

S2(config-if)#do sh ip int
S2(config-if)#do sh ip int b
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  up                    up
Vlan50                 192.168.50.102  YES manual up                    up
Vlan60                 192.168.60.102  YES manual up                    up
FastEthernet0/1        unassigned      YES unset  down                  down
FastEthernet0/2        unassigned      YES unset  down                  down
FastEthernet0/3        unassigned      YES unset  down                  down
FastEthernet0/4        unassigned      YES unset  down                  down
FastEthernet0/5        unassigned      YES unset  up                    up
FastEthernet0/6        unassigned      YES unset  up                    up
FastEthernet0/7        unassigned      YES unset  down                  down
FastEthernet0/8        unassigned      YES unset  down                  down
FastEthernet0/9        unassigned      YES unset  down                  down
FastEthernet0/10       unassigned      YES unset  down                  down
FastEthernet0/11       unassigned      YES unset  down                  down
FastEthernet0/12       unassigned      YES unset  down                  down
FastEthernet0/13       unassigned      YES unset  down                  down
FastEthernet0/14       unassigned      YES unset  down                  down
FastEthernet0/15       unassigned      YES unset  down                  down
FastEthernet0/16       unassigned      YES unset  down                  down
FastEthernet0/17       unassigned      YES unset  down                  down
FastEthernet0/18       unassigned      YES unset  down                  down
FastEthernet0/19       unassigned      YES unset  down                  down
FastEthernet0/20       unassigned      YES unset  down                  down
FastEthernet0/21       unassigned      YES unset  down                  down
FastEthernet0/22       unassigned      YES unset  down                  down
FastEthernet0/23       unassigned      YES unset  down                  down
FastEthernet0/24       unassigned      YES unset  up                    up

S2(config-if)#ping 192.168.50.101
              ^
% Invalid input detected at '^' marker.

S2(config-if)#do ping 192.168.50.101

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.101, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/2/8 ms
S2(config-if)#do ping 192.168.50.103

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.103, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
S2(config-if)#
S2#conf
*Mar  1 00:47:05.861: %SYS-5-CONFIG_I: Configured from console by con
S2#ping 192.168.50.107

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.107, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/2/8 ms
S2#ping 192.168.50.106

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.106, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
S2#ping 192.168.60.108

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.108, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/2/8 ms
S2#ping 192.168.60.106

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.106, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/3/9 ms
S2#ping 192.168.50.106

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.106, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
S2#
S2#ping 192.168.50.101

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.101, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/3/8 ms
S2#ping 192.168.60.101

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.101, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/4/9 ms
S2#ping 192.168.60.13

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.13, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/203/1007 ms
S2#ping 192.168.50.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/203/1007 ms
S2#ping 192.168.60.108

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.108, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/3/8 ms
S2#ping 192.168.50.108

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.108, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/4/9 ms
S2#ping 192.168.50.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.1, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
S2#ping 192.168.60.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/205/1015 ms
S2#conf
Configuring from terminal, memory, or network [terminal]?
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#line vt
S2(config)#line vty  0 1
S2(config-line)#no login
S2(config-line)#exit
S2(config)#exit
S2#te
*Mar  1 00:58:15.650: %SYS-5-CONFIG_I: Configured from console by conso
S2#telnet 192.168.60.1
Trying 192.168.60.1 ...
% Connection refused by remote host

S2#telnet 192.168.60.1
Trying 192.168.60.1 ...
% Connection refused by remote host

S2#telnet 192.168.60.1
Trying 192.168.60.1 ...
% Connection refused by remote host

S2#telnet 192.168.60.1
Trying 192.168.60.1 ...
% Connection refused by remote host

S2#telnet 192.168.50.101
Trying 192.168.50.101 ... Open

s1>exit

[Connection to 192.168.50.101 closed by foreign host]
S2#telnet 192.168.60.101
Trying 192.168.60.101 ... Open

s1>en
% No password set
s1>enable
% No password set
s1>config
Translating "config"...domain server (255.255.255.255)
% Unknown command or computer name, or unable to find computer address
s1>
s1>
s1>
s1>
s1>
s1>en
% No password set
s1>exit

[Connection to 192.168.60.101 closed by foreign host]
S2#do sh ip in
S2#do sh ip in b
      ^
% Invalid input detected at '^' marker.

S2#conf
Configuring from terminal, memory, or network [terminal]?
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#
S2(config)#int vl
S2(config)#int vlan 50
S2(config-if)#exit
S2(config)#int f0/5
S2(config-if)#sw
S2(config-if)#switchport port a
S2(config-if)#switchport port acc
S2(config-if)#switchport port access
                               ^
% Invalid input detected at '^' marker.

S2(config-if)#exit
S2(config)#line vty 0 1
S2(config-line)#pri
S2(config-line)#privilege 15
                          ^
% Invalid input detected at '^' marker.

S2(config-line)#privilegele 15
S2(config-line)#privilege level 15
S2(config-line)#tel
S2(config-line)#telnet 192.168.50.101
                  ^
% Invalid input detected at '^' marker.

S2(config-line)#do telnet 192.168.50.101
Trying 192.168.50.101 ... Open

s1#send
s1#who
    Line       User       Host(s)              Idle       Location
   0 con 0                idle                 00:00:49
   1 vty 0                idle                 00:00:00 192.168.60.7
*  2 vty 1                idle                 00:00:09 192.168.50.102

  Interface      User        Mode                     Idle     Peer Address

s1#
s1#exit

[Connection to 192.168.50.101 closed by foreign host]
S2(config-line)#exit
S2(config)#exit
S2#tel
*Mar  1 01:09:22.318: %SYS-5-CONFIG_I: Configured from console by console
S2#telnet 192.168.50.104
Trying 192.168.50.104 ... Open

S4>se
S4>sen
S4>en
% No password set
S4>sen
S4>send aa
     ^
% Invalid input detected at '^' marker.

S4>en
% No password set
S4>conf t
      ^
% Invalid input detected at '^' marker.

S4>en
% No password set
S4>exit

[Connection to 192.168.50.104 closed by foreign host]
S2#ping 192.168.60.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/205/1006 ms
S2#ping 192.168.50.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.50.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/4/9 ms
S2#ping 192.168.60.6

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.6, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/203/1006 ms
S2#conf
Configuring from terminal, memory, or network [terminal]?
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#int f0/5
S2(config-if)#swi
S2(config-if)#switchport mo
S2(config-if)#switchport mode ac
S2(config-if)#switchport mode access vl
S2(config-if)#switchport mode access vlan 60
                                     ^
% Invalid input detected at '^' marker.

S2(config-if)#switchport access vlan 60
S2(config-if)#do ping 192.168.60.12

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.12, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
S2(config-if)#do sh
S2(config-if)#do sh vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/7, Fa0/8, Fa0/9, Fa0/10
                                                Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20, Fa0/21, Fa0/22
                                                Fa0/23, Gi0/1, Gi0/2
50   GREEN                            active
60   BLUE                             active    Fa0/5, Fa0/6
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
50   enet  100050     1500  -      -      -        -    -        0      0
60   enet  100060     1500  -      -      -        -    -        0      0
1002 fddi  101002     1500  -      -      -        -    -        0      0
1003 tr    101003     1500  -      -      -        -    -        0      0
1004 fdnet 101004     1500  -      -      -        ieee -        0      0
1005 trnet 101005     1500  -      -      -        ibm  -        0      0

Remote SPAN VLANs
------------------------------------------------------------------------------


Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------

S2(config-if)#
S2(config-if)#
S2(config-if)#
S2(config-if)#do ping 192.168.60.12

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.12, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/3/8 ms
S2(config-if)#do ping 192.168.60.11

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.60.11, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/203/1007 ms
S2(config-if)#int f0/5
S2(config-if)#swi
S2(config-if)#switchport p
S2(config-if)#switchport mo
S2(config-if)#switchport mode p
S2(config-if)#switchport mode p
S2(config-if)#switchport mode p
S2(config-if)#switchport ?
  access         Set access mode characteristics of the interface
  autostate      Include or exclude this port from vlan link up calculation
  backup         Set backup for the interface
  block          Disable forwarding of unknown uni/multi cast addresses
  host           Set port host
  mode           Set trunking mode of the interface
  nonegotiate    Device will not engage in negotiation protocol on this
                 interface
  port-security  Security related command
  priority       Set appliance 802.1p priority
  protected      Configure an interface to be a protected port
  trunk          Set trunking characteristics of the interface
  voice          Voice appliance attributes

S2(config-if)#switchport pro
S2(config-if)#switchport protected ?
  <cr>

S2(config-if)#switchport protected
S2(config-if)#int f0/6
S2(config-if)#switchport protected
S2(config-if)#
```