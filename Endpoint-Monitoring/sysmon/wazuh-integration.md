## Symon integration with Wazuh

Hər iki endpoint üçün ardıcıllıq aşağıdakı kimi olacaq:


**1.Konfiqurasiya faylının ehtiyat nüsxəsini yarat:**
```
Copy-Item "C:\Program Files (x86)\ossec-agent\ossec.conf" `
"C:\Program Files (x86)\ossec-agent\ossec.conf.bak"
```


**Sonra faylı Notepad ilə aç:**
```
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```


**Mövcud <ossec_config> blokunun daxilində, sonuncu </ossec_config> sətrindən əvvəl aşağıdakı hissəni əlavə et:**
```
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```


**Wazuh Agent servisini yenidən başlat**
```
Restart-Service -Name WazuhSvc
```


**Daha sonra agent logunda Sysmon kanalının analiz edildiyini yoxla:**
```
Select-String `
-Path "C:\Program Files (x86)\ossec-agent\ossec.log" `
-Pattern "Sysmon"
```
