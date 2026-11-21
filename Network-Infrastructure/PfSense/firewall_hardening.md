## PfSense Firewall hardening
Əvvəlcə pfSense-də Alias yaradacağıq. Alias bir neçə IP və ya portu vahid ad altında toplamağa imkan verir.


**1. AD_TCP_PORTS alias-ı**
```
Firewall → Aliases → IP → Ports → Add
```

| Sahə | Dəyər |
|------|-------|
| Name | AD_TCP_PORTS |
| Description |	Required Active Directory TCP ports |
| Type | Port(s) |

```
88
135
389
445
464
636
3268
3269
49152:65535
```

Bunlar Kerberos, RPC, LDAP, SMB, Global Catalog və dinamik RPC üçündür. 636 və 3269 yalnız LDAPS və SSL Global Catalog istifadə ediləndə lazımdır.

**2. AD_UDP_PORTS alias-ı**

| Sahə | Dəyər |
|------|-------|
| Name | AD_UDP_PORTS |
| Description |	Required Active Directory UDP ports |
| Type | Port(s) |

```
88
123
389
464
```

**3. RFC1918_NETS alias-ı**
Bu alias daxili IPv4 şəbəkələrini müəyyən edəcək.
```
Firewall → Aliases → IP → Networks → Add
```
| Sahə | Dəyər |
|------|-------|
| Name | RFC1918_NETS |
| Description |	Private IPv4 address ranges |
| Type | Network(s) |

Networks:
```
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```
