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
