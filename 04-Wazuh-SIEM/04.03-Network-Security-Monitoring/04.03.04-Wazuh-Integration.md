## Suricara integration to Wazuh

### EVE JSON Output-u aktivləşdirmək
Suricata müxtəlif hadisələri ayrı-ayrı log fayllarında saxlaya bilir. EVE (Extensible Event Format) isə hadisələri strukturlaşdırılmış JSON formatında bir faylda toplayır. Bu format Wazuh kimi SIEM sistemlərinin logları analiz etməsini asanlaşdırır.


Hər iki interfeysdə JSON outputu aktivləşdirmək üçün aşağıdakıları edirik:

1.pfSense panelinə daxil ol.
2.Services → Suricata → Interfaces bölməsinə keç.
3.Interface seç


Aşağıdakı parametrləri seçirik:
| Parametr | Dəyər |
|-----|-------|
| EVE JSON Log | Enable |
| EVE Output Type	| FILE |
| EVE Log Alerts | Enable |
