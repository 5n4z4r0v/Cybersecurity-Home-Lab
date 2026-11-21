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

1.Ilk olaraq sysmon-u Micorosoft-un rəsmi səhifəsindən yükləməliyik:[Sysmin download]([url](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon))


