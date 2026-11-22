## Ubuntu serverin hazırlanması


Paket siyahısının yenilənməsi:
```
sudo apt update
```

Mövcud paketlərin yenilənməsi:
```
sudo apt upgrade -y
```


Lazımı utilitlərin quraşdırılması:
```
sudo apt install -y curl wget gnupg apt-transport-https lsb-release unzip
```

Hostname təyin edilməsi:
```
sudo hostnamectl set-hostname wazuh-server
```
