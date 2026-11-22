## Linode CLoud Firewall 
Bu mərhələdə yalnız Linode Cloud Firewall yaradacağıq və SSH girişini qoruyacağıq. Başqa heç bir portu hələ dəyişmirik.
Linode Cloud Firewall VPS-in qarşısında işləyən firewall-dur. Ubuntu serverinə trafik çatmamışdan əvvəl onu filtrləyir.

Bizim məqsədimiz:
```
- SSH bağlantısını yalnız icazə verdiyimiz IP-dən qəbul etmək.
- Wazuh Dashboard-ı hələlik açıq saxlamadan, növbəti addımda məhdudlaşdırmaq.
- Digər bütün inbound bağlantıları bloklamaq.
```

Firewall configuration:
| Parametr | Dəyər |
|----------|-------|
| Label |	wazuh-firewall |
| Inbound Policy | Drop |
| Outbound Policy |	Accept |

<img width="1616" height="111" alt="image" src="https://github.com/user-attachments/assets/8fa54362-03fa-446f-a3da-999873109df8" />

### SSH allow rule
Yaratdiğımız Wazuh Fw-da SSH yalnız bizim İP-den bağlanmaq üçün rule yazarıq(Çünki Fw yaradarkən inbound trafikə drop vermişdik):
| Parametr |	Dəyər |
|----------|--------|
| Label |	Allow-SSH |
| Action | Accept |
| Protocol | TCP |
| Port | 22 |
| Source | IPv4 |
| Source Address | Public IP |
| Netmask | / CIDR	/32 |
