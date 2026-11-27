## Agent integration over VPN
Əvvəlcə PfSense-də 1515 və 1514 portları üçün yazdığımız firewall rule-in işləyib-işləmədiyini yoxlayaq:

**DC01:**


<img width="757" height="449" alt="image" src="https://github.com/user-attachments/assets/ca0ec2c6-2245-4e14-812e-712ac080350a" />

**Client:**


<img width="582" height="313" alt="image" src="https://github.com/user-attachments/assets/8f510c6e-a87e-46c0-b8aa-2c8911ceef65" />

### Wazuh agent-in quraşdırılması
Quraşdırmanı həm DC01 həm də Client cihazında aşağıdakı qayda ilə həyata keçirə bilərik:
Rəsmi wazuh manager-dən Wazuh-un versiyasına uyğun olaraq agent msi paketini yükləyə bilərik: [Wazuh Windows Agent Packages](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)


GUİ ilə quraşdırma zamanı iki şey tələb olunur:


<img width="391" height="343" alt="image" src="https://github.com/user-attachments/assets/f6b5d0a2-187e-40c4-989a-46c168cd6a55" />


Manager IP olaraq linode ubuntu serverin wg0 interfeysinin IP adressini yəni 10.10.100.1 əlavə edəcik.

**1. Authentication key-in  yaradılması:**
```
sudo /var/ossec/bin/manage_agents
```


Açılan menyuda:
1. A — Add an agent seç.
2. Agent name: DC01
3. IP address: any
4. Təsdiq üçün y daxil et.
5. Agent yaradıldıqdan sonra E — Extract key seç.
6. DC01 üçün yaradılmış Agent ID-ni daxil et.
7. Ekranda göstərilən key-i kopyala.


<img width="416" height="474" alt="image" src="https://github.com/user-attachments/assets/40301349-0f51-455f-befa-e42b3ba3d443" />


Hər iki agenti endpoint-lərə quraşdırdıqdan sonra Wazuh dashboard-da Manage Agents hissədə hər iki agent-in vəziyyətinə baxa bilərik:
<img width="1870" height="380" alt="image" src="https://github.com/user-attachments/assets/4bc384c7-bbeb-431e-9387-1869c9b0876d" />


