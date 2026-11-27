## Suricata interface configuration
Suricata hansı şəbəkə interfeysində işləyirsə, həmin interfeysdən keçən və ona görünən trafiki analiz edə bilir.LAN və SERVER interfeys-lərində İDS rejimini aktiv edəcəyik.


Suricata IDS/IPS-in PfSense interfeys-lərdə qurulması:


```
Services → Suricata → Interfaces
1. + Add düyməsini seç.
2. Interface olaraq LAN seç.
3. Enable seçimini aktivləşdir.
4.IPS Mode / Block Offenders funksiyasını aktivləşdirmə.
5.Save et.
```
