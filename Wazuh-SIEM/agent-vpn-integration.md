## Agent integration over VPN
Əvvəlcə PfSense-də 1515 və 1514 portları üçün yazdığımız firewall rule-in işləyib-işləmədiyini yoxlayaq:

**DC01:**


<img width="757" height="449" alt="image" src="https://github.com/user-attachments/assets/ca0ec2c6-2245-4e14-812e-712ac080350a" />

**Client:**


<img width="582" height="313" alt="image" src="https://github.com/user-attachments/assets/8f510c6e-a87e-46c0-b8aa-2c8911ceef65" />

### Wazuh agent-in quraşdırılması
Quraşdırmanı həm DC01 həm də Client cihazında aşağıdakı qayda ilə həyata keçirə bilərik:
Rəsmi wazuh manager-dən Wazuh-un versiyasına uyğun olaraq agent msi paketini yükləyə bilərik: [Wazuh Windows Agent Packages](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
