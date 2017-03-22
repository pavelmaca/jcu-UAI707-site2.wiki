# Konfigurace výchozí brány na routeru
```
Rx(conf)#int f0/1.109

Rx(config-subif)#encapsulation dot1Q 109
Rx(config-subif)#ip address 192.168.109.254 255.255.255.0


// porty jsou ve výchozím stavu down, musí se manuálně nahodit
Rx(confi-if)# no shutdown
```