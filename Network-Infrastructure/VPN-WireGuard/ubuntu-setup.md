## Ubuntu WireGuard setup

WireGuard Linux kernel səviyyəsində işləyən müasir VPN texnologiyasıdır. Ubuntu serverimizdə onu quraşdıraraq wg0 adlı VPN interfeysi yaradacağıq.

### Quraşdırma
Ubuntu SSH terminalda:
```
sudo apt update
sudo apt install wireguard -y
```

Quraşdırmanın uğurlu olduğunu yoxla:

```
wg --version
```

### WireGuard üçün İP forwarding 
Linode serveri gələcəkdə VPN tunelindən gələn trafiki öz şəbəkə interfeysləri arasında yönləndirə bilməlidir.
```
sudo nano /etc/sysctl.d/99-wireguard.conf
net.ipv4.ip_forward=1
sudo sysctl --system
```

### WireGuard açarlarının yaradılması
WireGuard hər peer üçün public/private key cütündən istifadə edir.
- Private key: Gizli saxlanılır, heç kimlə paylaşılmır.
- Public key: Digər peer-ə verilir və konfiqurasiyada istifadə olunur.
```
sudo mkdir -p /etc/wireguard
sudo chmod 700 /etc/wireguard
cd /etc/wireguard
sudo sh -c 'wg genkey | tee server_private.key | wg pubkey > server_public.key'
sudo chmod 600 /etc/wireguard/server_private.key
sudo chmod 644 /etc/wireguard/server_public.key
sudo cat /etc/wireguard/server_public.key
```

### Firewall üçün UDP/51820
WireGuard bağlantısı UDP 51820 portundan istifadə edəcək.
| Parametr | Dəyər |
|----------|--------|
| Label |	Allow-WireGuard |
| Action | Accept |
| Protocol | UDP |
| Port | 51820 |
| Source | Any IPv4 (0.0.0.0/0) |

Ubuntu Firewall üçün:
```
sudo ufw allow 51820/udp
```




## Ubuntu wg0 konfiqurasiyası

Konfiqurasiya faylını yaratmaq
```
sudo nano /etc/wireguard/wg0.conf
```

Fayla aşağıdakı konfiqurasiyanı yazırıq:
```
[Interface]
Address = 10.10.100.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY
```

Konfiqurasiya faylında Private Key saxlandığı üçün ona yalnız root istifadəçisinin girişini təmin edirik:
```
sudo chmod 600 /etc/wireguard/wg0.conf
```

WireGuard interfeysini aktivləşdirmək:
```
sudo systemctl enable --now wg-quick@wg0
```
