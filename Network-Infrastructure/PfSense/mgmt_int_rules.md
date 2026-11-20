## PfSense-də Rule yazılması
| Şəbəkə | Siyasət |
|--------|---------|
| MGMT | pfSense idarəetməsinə icazə |
| LAN |	Lazımi internet və AD xidmətlərinə icazə |
| SERVER	| Lazımi server trafikləri |
| TESTING	| Məhdud giriş, digər şəbəkələrə nəzarətli icazə |
| WAN |	Daxili şəbəkələrə icazəsiz giriş bloklanır |

**Qeyd:** Rule-lar trafikin daxil olduğu interfeysə tətbiq edilir.

### Rule 01- MGMT — pfSense WebGUI-yə giriş
Məqsədimiz yalnız Management şəbəkəsindən pfSense-in idarəetmə panelinə girişə icazə verməkdir.

| Parametr | Dəyər |
|----------|-------|
| Action | Pass |
| Interface |	MGMT |
| Address Family | IPv4 |
| Protocol | TCP |
| Source | MGMT net |
| Source | Port	Any |
| Destination	| This Firewall |
| Destination Port Range | HTTPS (443) |
| Description	| Allow MGMT to pfSense WebGUI |

### Rule 02 — MGMT → DC01 DNS
Məqsəd: Management şəbəkəsindəki kompüterlərin Active Directory DNS serverindən istifadə etməsinə icazə vermək.

| Parametr | Dəyər |
|----------|-------|
| Action | Pass |
| Interface	| MGMT |
| Address Family | IPv4 |
| Protocol | TCP/UDP |
| Source | MGMT net |
| Source Port |	Any |
| Destination	| Single host or alias |
| Destination Address |	10.10.20.10 |
| Destination Port | DNS (53) |
| Description |	Allow MGMT DNS to DC01 |

### Rule 03 — MGMT → DC01 RDP
Məqsəd: Management şəbəkəsindən Domain Controller-ə Remote Desktop Protocol (RDP) vasitəsilə uzaqdan qoşulmağa icazə vermək.

| Parametr | Dəyər |
|----------|-------|
| Action | Pass |
| Interface	| MGMT |
| Address Family | IPv4 | 
| Protocol | TCP |
| Source | MGMT net |
| Source | Port	Any |
| Destination	| Single host or alias |
| Destination | Address	10.10.20.10 |
| Destination | Port	RDP (3389) |
| Description	| Allow MGMT RDP to DC01 |

