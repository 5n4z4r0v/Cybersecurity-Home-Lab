## Wazuh All-in-one quraşdırılması

| Wazuh Version | 4.14 |
|---------------|------|
| Deployment | All-in-One |
| Components | Manager, Indexer, Dashboard |
| Deployment Host | Linode Ubuntu VPS |

Installation assistant skript-in yüklənməsi:
```
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

Wazuh-un quraşdırılması:
```
sudo bash ./wazuh-install.sh -a
```

Skript avtomatik olaraq:
```
1. Wazuh Indexer-i quraşdıracaq.
2. Wazuh Manager-i quraşdıracaq.
3. Wazuh Dashboard-u quraşdıracaq.
4. Komponentlər arasında sertifikat və konfiqurasiyaları yaradacaq.
5. Dashboard üçün giriş məlumatlarını təqdim edəcək.
```


Quraşdırmadan sonra wazuh servislerinin işləkliyini yoxlayırıq:
```
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

<img width="1232" height="168" alt="image" src="https://github.com/user-attachments/assets/035d3c84-ed96-4872-8fe1-6504ccc9fddc" />
<img width="1459" height="261" alt="image" src="https://github.com/user-attachments/assets/c4b2c320-2120-4661-ae70-4c5a5ed01d5a" />
<img width="1447" height="237" alt="image" src="https://github.com/user-attachments/assets/51757c52-beb6-4503-afbc-fbf29e3be1ed" />

