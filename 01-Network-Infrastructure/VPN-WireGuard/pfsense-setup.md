## pfSense WireGuard konfiqurasiyası
pfSense-də WireGuard funksiyasını aktivləşdiririk. Bundan sonra pfSense VPN tunelini idarə edə, peer-lərlə əlaqə yarada və lokal şəbəkələrin trafikini tunelə yönləndirə biləcək.

pfSense WebGUI-yə daxil ol:
1. System bölməsinə keç.
2. Package Manager seç.
3. Available Packages bölməsini aç.
4. Axtarış hissəsində wireguard yaz.
5. WireGuard paketini tap və Install düyməsinə kliklə.
6. Quraşdırmanın tamamlanmasını gözlə.


<img width="1170" height="663" alt="image" src="https://github.com/user-attachments/assets/0baf14de-2525-40be-9913-3dad21b7359d" />

### pfSense Key Pair
pfSense-də açar yarat
1. pfSense WebGUI-yə daxil ol.
2. VPN → WireGuard bölməsini aç.
3. Tunnels hissəsinə keç.
4. Add Tunnel düyməsinə kliklə.

| Parametr | Dəyər |
|---------|-------|
| Description |	WG-LINODE |
| Listen Port |	51820 |
| Interface Keys | Generate |

### pfSense Public Key-i Ubuntu-ya əlavə edilməsi
```
sudo nano /etc/wireguard/wg0.conf
```
Konfiqurasiya faylına aşağıdakıları əlavə edirik:
```
[Peer]
# pfSense Firewall
PublicKey = PFSENSE_PUBLIC_KEY
AllowedIPs = 10.10.100.2/32, 10.10.10.0/24, 10.10.20.0/24, 10.10.30.0/24, 10.10.50.0/24
```

Fayl icazələrini yoxla:
```
sudo chmod 600 /etc/wireguard/wg0.conf
```

WireGuard servisini yenidən başladırıq:
```
sudo systemctl restart wg-quick@wg0
```

### PfSense-də Ubuntu Peer yaratmaq
İndiyə qədər Ubuntu pfSense-i tanıyır. İndi isə pfSense-ə Ubuntu serverin Public Key və VPN ünvanını tanıdacağıq.
pfSense WebGUI-yə daxil ol:
```
1. VPN → WireGuard bölməsinə keç.
2. Peers tabını aç.
3. Add Peer düyməsinə kliklə.
```

| Parametr | Dəyər |
|---------|-----|
|Enable | Aktiv |
| Tunnel | WG-LINODE |
| Description |	LINODE-UBUNTU |
| Dynamic Endpoint | Deaktiv |
| Endpoint Address | Linode Ubuntu Public IP |
| Endpoint Port |	51820 |
| Public Key |	Ubuntu serverin Public Key-i |
| Allowed IPs |	10.10.100.1/32 |
| Persistent Keepalive | 25 saniyə |

<img width="1293" height="758" alt="image" src="https://github.com/user-attachments/assets/73a1e45e-2cf0-48d6-955c-55a69d0b4e0a" />

### pfSense-ə VPN IP təyin etmək

pfSense-də Interfaces → Assignments bölməsinə keç.


Available network ports siyahısında WireGuard tunelini (tun_wg0, wg0 və ya oxşar adla) tap.


Onu seçib Add düyməsinə bas.


Yaranan yeni interfeysə daxil ol və:
- Enable: aktiv et.
- Description: WG_LINODE
- IPv4 Configuration Type: Static IPv4
- IPv4 Address: 10.10.100.2/24

<img width="1133" height="347" alt="image" src="https://github.com/user-attachments/assets/59cfb34e-1bc5-4254-a2f7-ccc190138884" />


<img width="1200" height="291" alt="image" src="https://github.com/user-attachments/assets/6527f472-b001-4ff5-9738-3b04fdbf61fd" />

Ping test:
<img width="642" height="243" alt="image" src="https://github.com/user-attachments/assets/35e097ce-857f-4b65-9cda-c9e49e49aa8b" />

