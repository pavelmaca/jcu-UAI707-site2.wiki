přepnutí portů 5 a 6 do modů access

int range f0/5 - 6
S2(config-if-range)#switchport mode acc
exit

Stav interfacu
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



Přidání portu do VLAn (pokud neexistuje, tak jí vytvoří)
S2(config)#int f0/5
S2(config-if)#switchport access vlan 50
% Access VLAN does not exist. Creating vlan 50

Pojmevání VLAN podle sebe
S2(config-if)#vlan 50
S2(config-vlan)#name GREEN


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


nastavení na port 24 mode trunk
int range f0/24
S2(config-if)#switchport mode trunk


nastavení IP adresy na VLAN
S2(config)#int vlan 50
S2(config-if)#ip add 192.168.50.102 255.255.255.0

S2(config-if)#do sh ip int b
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  up                    up
Vlan50                 192.168.50.102  YES manual up                    up
Vlan60                 192.168.60.102  YES manual up                    up


login do telnetu bez loginu - pro zrychlení konfigurace (laboratoř only)
S2(config)#line vt
S2(config)#line vty  0 1
S2(config-line)#no login
S2(config-line)#privilege 15


//protected port
// v rámci jendé vlan a jednoho switche! oddlí porty 5 a 6
// nepůjde ping z 5 na 6 a opačně
// nutné nastavit na obou portech!
S2(config-if)#int f0/5
S2(config-if)#switchport protected
S2(config-if)#int f0/6
S2(config-if)#switchport protected
