## Lan interface rule

### Allow CLIENT01 DNS to DC01
| Parametr | Dəyər |
|----------|-------|
| Interface | OPT3 |
| Protocol | TCP/UDP |
| Source | OPT3 net |
| Destination | 10.10.20.10 |
| Destination port | 53 (DNS) |
| Description |  Allow CLIENT01 DNS to DC01 |


### Allow CLIENT01 Kerberos to DC01
AD-a client qoşan zaman kerberos (88) protokolu işləyir bu səbəbdən kerberos trafikinə də icazə verməliyik.
| Parametr	| Dəyər |
| Action | Pass |
| Interface	| OPT3 |
| Address Family | IPv4 |
| Protocol | TCP/UDP |
| Source | OPT3 net |
| Destination |	Single host or alias |
| Destination | Address	10.10.20.10 |
| Destination Port |	Kerberos (88) |
| Description	| Allow CLIENT01 Kerberos to DC01 |
| Log |	Enable | 
