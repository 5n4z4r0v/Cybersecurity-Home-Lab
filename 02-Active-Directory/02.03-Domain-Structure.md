## Domain Structure-in yaradılması
**Organizational Unit** – Active Directory daxilində obyektləri qruplaşdırmaq və onlara GPO tətbiq etmək üçün istifadə olunan məntiqi konteynerdir.

OU Arxitekturası:
```
cyberlab.local
│
├── CyberLab
│   ├── Users
│   ├── Groups
│   ├── Workstations
│   ├── Servers
│   └── Service Accounts
│
└── Domain Controllers
```

Yeni OU yaradılması həm powershell ilə həm də Tool -> ADUC-dan edilə bilər.
<img width="939" height="671" alt="image" src="https://github.com/user-attachments/assets/eabb93d6-d8db-48f4-8e40-6873b247c5e3" />

Son olaraq OU structure aşağıdakı kimi olacaq : 

<img width="931" height="618" alt="image" src="https://github.com/user-attachments/assets/3d001757-6294-42ca-9ab3-e4a66e164752" />

