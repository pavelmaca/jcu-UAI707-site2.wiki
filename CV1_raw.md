// Přehled portů a jejich stav
```cisco
S2-Maca(config-if)#do sh ip int br
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  administratively down down
FastEthernet0/1        unassigned      YES unset  down                  down
FastEthernet0/2        unassigned      YES unset  down                  down
FastEthernet0/3        unassigned      YES unset  down                  down
FastEthernet0/4        unassigned      YES unset  down                  down
FastEthernet0/5        unassigned      YES unset  down                  down
FastEthernet0/6        unassigned      YES unset  down                  down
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
```

```Switch(config)#hostname S2-Maca // pojmenování zařízení```

// nakonfigurování IP adresy zařízení
```
S2-Maca(config)#int vlan
S2-Maca(config-if)#ip address 192.168.102.2 255.255.255.0
```
```
S2-Maca(config-if)#shutdown // vypnutí potu admnistrátorem
S2-Maca(config-if)#no shutdown // zapnutí portu
```

```
// Konigurace prvních třech připojení
S2-Maca(config)#line vty 0 2
S2-Maca(config-line)#transport input all // zapne ssh a vse ostatni
```

```
// cas za jakou dobu to vzkopne z terminalu po necinosi
S2-Maca(config-line)#exec-timeout 
```

Pro přístup přes SSH je potřeba vygenerovat klíč:  
1) musí být nastaveno domain-name  
`S2-Maca(config)#ip domain-name site.lab`

```S2-Maca(config)#crypto key generate
The name for the keys will be: S2-Maca.site.lab
Choose the size of the key modulus in the range of 360 to 2048 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 1024
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
```

Založení VLAN
```
S2-Maca(config)#vlan 2
S2-Maca(config-vlan)#name DVOJKA // pojenovní VLAN
S2-Maca(config-vlan)#do sh vlan // vypíše všechny vlna odkudkoli
// vlan nemá na počátku nataven port
// připojení portu na vlan
S2-Maca(config)#int f0/20  // přepntí do konfigurace portu
S2-Maca(config-if)#switchport access vlan 2  //nastavneí portu k vlan 2 (odpojí od původní vlan!)
```

// přepnutí módu na portu (access přístupový, trunk pokud je na něj připjen další aktivní prvek)
```
S2-Maca(config-if)#switchport mode ?
```

// nastavení IP adresy na Vlan 2
```
S2-Maca(config)#int vlan 2
S2-Maca(config-if)#ip address 172.20.2.100 255.255.255.0
```

// uložení konfigurce do souboru  
`copy run flash:macapa00.conf`

//načení konfigurace ze souboru  
`copy flash:macapa00.conf run`

// obnova konfigurace do výchozího nastavení
e

vlany zůstanou, smazat přes   
`delete flash:vlan.dat`