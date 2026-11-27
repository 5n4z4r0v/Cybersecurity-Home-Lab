## Active Directory role quraşdırılması
Server Manager -> Add roles and features

<img width="959" height="496" alt="image" src="https://github.com/user-attachments/assets/3b1de0fa-5247-480b-92c1-5f5cdb91f6cd" />

Server olaraq DC01 seçilir.

<img width="960" height="662" alt="image" src="https://github.com/user-attachments/assets/08ff039f-2bf4-4fb9-8444-4a4d7e317611" />

<img width="963" height="640" alt="image" src="https://github.com/user-attachments/assets/038547ef-9b01-4275-87cb-704a1eb5b83d" />

Quraşdırma bitdikdən sonra sağ yuxarıda bildiriş gələcək "Promote this server to a domain controller"

<img width="427" height="332" alt="image" src="https://github.com/user-attachments/assets/3507f4a4-fb3c-4de1-89b6-e3846766811e" />

Deployment configuration-da yeni forest yaradib domain adini daxil edirik.

<img width="887" height="387" alt="image" src="https://github.com/user-attachments/assets/fe06db5a-6894-4521-ad8e-a98dd61dca9e" />

DSRM üçün güclü parol təyin edirik.

<img width="946" height="693" alt="image" src="https://github.com/user-attachments/assets/fd9399c7-182d-4e24-8d6d-58c5b03979ad" />

<img width="932" height="659" alt="image" src="https://github.com/user-attachments/assets/64fc7498-186c-4f27-ad8e-335476585fe9" />

DNS Options bölməsində delegation warning çıxarsa, bu laboratoriya üçün normaldır. Next bas.



1.Additional Options bölməsində NetBIOS adı CYBERLAB olmalıdır.

2.Paths bölməsində standart yolları saxla.

3.Review Options → Next.

4.Prerequisites Check tamamlandıqdan sonra Install bas.

5.Server avtomatik restart olunacaq.

Server açıldıqdan sonra aşağıdakı PowerShell komandaları ilə domain-də olduğumuzu təsdiq edə bilərik.
```
Get-ADDomain
Get-ADForest
Get-ADDomainController
nslookup cyberlab.local
```
<img width="1433" height="762" alt="image" src="https://github.com/user-attachments/assets/b0d5e64d-e139-410f-bffc-6f46b91d5866" />

<img width="462" height="198" alt="image" src="https://github.com/user-attachments/assets/06c8fd7f-f200-455b-9b58-459bd5529c2a" />




