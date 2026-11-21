## Sysmon deployment

Windows-un standart Event Log mexanizmi ilə müqayisədə Sysmon daha detallı təhlükəsizlik telemetriyası təqdim edir.Sysmon Windows Event Log daxilində təhlükəsizlik hadisələri yaradacaq. Wazuh Agent sonradan bu hadisələri SIEM-ə ötürəcək.

| Event ID | Hadisə |
|----------|--------|
| 1 |	Process Creation |
| 3 |	Network Connection |
| 7 |	Image Loaded |
| 10 | Process Access |
| 11 | File Create |
| 12–14 |	Registry Events |
| 22 | DNS Query |
| 23, 26 | File Delete |

1.Ilk olaraq sysmon-u Micorosoft-un rəsmi səhifəsindən yükləməliyik: [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)


2.Zip-dən çıxardıqdan sonra config faylini yaratmalıyıq,aşağıdakı github linkindən istifadə edərək hazır config faylını yükləyə bilərik. [Configuration File](https://gist.github.com/berthayes/7a709e6e2e3793ecf7db73c962786767#file-sysmonconfig-xml)


3.Daha sonra Sysmon-un olduğu qovluqa gedərək sysmon-u quraşdıra bilərsiz.
```
cd C:\Sysmon
.\Sysmon64.exe -accepteula -i C:\Sysmon\sysmonconfig.xml
```

Sysmon loglarına baxmaq üçün aşağıdakı iki üsuldan istifadə edə bilərsiniz.
```
Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational
```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName
```

```

