## WireGuard Site-to-Site VPN
Burada local PfSense firewall ilə Linode Ubuntu VPS arasında site-to-site VPN tunnel yaradacıq.

### VPN arxitekturası
| VPN Technology | WireGuard |
|----------------|-----------|
| Transport Protocol | UDP |
| VPN Port | 51820 |
| VPN Subnet | 10.10.100.0/24 |

### VPN IP addressing
| Component | IP Address |
|---|---|
| Linode Ubuntu (wg0) | 10.10.100.1/24 |
| pfSense WireGuard | 10.10.100.2/24 |

### Connection Design

- pfSense VPN bağlantısını işə salır.
- Linode Ubuntu, WireGuard son nöqtəsi kimi çıxış edir.
- Davamlı Keepalive: 25 saniyə.
- Yerli şəbəkələr VPS ilə şifrələnmiş WireGuard tuneli vasitəsilə əlaqə qurur.

