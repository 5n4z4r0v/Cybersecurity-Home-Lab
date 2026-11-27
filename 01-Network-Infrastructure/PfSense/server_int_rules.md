### Allow DC01 DNS to External DNS Servers
Məqsəd: DC01-in xarici DNS serverlərinə müraciət etməsinə icazə vermək.Məsələn, istifadəçi google.com ünvanını açmaq istəyəndə DC01-in DNS xidməti həmin domenin IP ünvanını tapmalıdır. Bunun üçün DNS Forwarders vasitəsilə xarici DNS serverlərindən istifadə edə bilərik.Əvvəlcə iki xarici DNS serveri bir alias daxilində qruplaşdıraq.
```
Firewall → Aliases → IP → Add
```

| Parametr | Dəyər |
|----------|-------|
| Name | UPSTREAM_DNS |
| Type | Host(s) |
| IP or FQDN | 1.1.1.1 |
| IP or FQDN | 8.8.8.8 |
| Description	| External DNS Servers |

### Rule 01 — Allow DC01 DNS to External DNS

| Parametr | Dəyər |
|----------|-------|
| Action | Pass |
| Interface | SERVER |
| Address Family | IPv4 |
| Protocol | TCP/UDP |
| Source | Single host |
| Source Address | 10.10.20.10 |
| Destination |	Single host or alias |
| Destination	| UPSTREAM_DNS |
| Destination Port | DNS (53) |
| Description |	Allow DC01 External DNS |
