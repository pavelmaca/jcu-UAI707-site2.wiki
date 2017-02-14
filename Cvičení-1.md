# Úvodní konfigurace switche

## Módy v konzoliy
- `S2-Maca>` - uživatelský mód
- `S2-Maca#` - po příkazu `enable`, read-only
- `S2-Maca(config)#` - po příkazu `configure terminal` mód konfigurace zařízení
- `S2-Maca(config-if)#`  - konfigurace interfacu (např `interface vlan`)
- `S2-Maca(config-line)#` - konfigurace konzole (např `line vty 0`)


## Nastavení hesla pro přístup pře konzoli (nazašifrované)
```ssh
host(config)#line console 0`
host(config-line)#password heslo`
host(config-line)#login //aktivuje přihlášení heslem
```





