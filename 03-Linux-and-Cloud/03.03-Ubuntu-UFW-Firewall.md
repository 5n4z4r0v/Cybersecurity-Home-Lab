## Ubuntu UFW firewall configuration
UFW (Uncomplicated Firewall) Ubuntu-nun host-based firewall mexanizmidir.

İki firewall qatımız olacaq:
- Linode Cloud Firewall: Trafiki VPS-ə çatmamış filtrləyir.
- UFW: Trafiki Ubuntu əməliyyat sistemi səviyyəsində filtrləyir.
Beləliklə, müdafiəni iki səviyyədə qururuq.


Əvvəlcə daxil olan trafiki standart olaraq bloklayırıq:
```
sudo ufw default deny incoming
```

Serverdən xaricə gedən trafiki açıq saxlayırıq:
```
sudo ufw default allow outgoing
```

İndi SSH üçün icazə yaradırıq:
```
sudo ufw allow from ADMIN_PUBLIC_IP/32 to any port 22 proto tcp
```

Dashboard üçün də eyni qaydanı yaradırıq:
```
sudo ufw allow from ADMIN_PUBLIC_IP/32 to any port 443 proto tcp
```

Qaydaları yoxla:
```
sudo ufw status verbose
```

<img width="811" height="247" alt="image" src="https://github.com/user-attachments/assets/435e2e2b-1253-45fc-b016-fedb90208256" />

