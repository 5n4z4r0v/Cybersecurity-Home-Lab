## Firewall rules for wazuh agents
Wazuh agentləri Windows server  və Client (Win10) cihazlarına quracağıq.Bu səbəbdən firewall-da 1514 (Agent-Manager kommunikasiya) və 1515 (Agent qeydiyyatı) portlarına gələn trafikə icazə verməliyik.


### Rule 01 — Wazuh Agent Communication
Aşağıda verilmiş hər iki qaydanı həm SERVER həm də LAN interface tətbiq edəcik.

| Parametr | Dəyər |
|---------|-------|
| Action | Pass |
| Protocol | TCP |
| Source | Single host: 10.10.20.10 və ya 10.10.10.100 |
| Destination |	Single host: 10.10.100.1 |
| Destination Port | 1514 |
| Description	| Allow-DC01-Wazuh-1514 or Allow-Client-Wazuh-1514 | 

### Rule 02 - Wazuh Agent Enrollment

| Parametr | Dəyər |
|------|-------|
| Action | Pass |
| Protocol | TCP |
| Source | Single host: 10.10.20.10 və ya 10.10.10.100 |
| Destination	| Single host: 10.10.100.1 |
| Destination Port | 1515 |
| Description	| Allow-DC01-Wazuh-1515 or Allow-Client-Wazuh-1515 |


<img width="1131" height="215" alt="image" src="https://github.com/user-attachments/assets/26f1dcae-54a8-48b4-9168-4290c71dfbab" />


<img width="1148" height="242" alt="image" src="https://github.com/user-attachments/assets/f8ba991c-c3fb-4223-9470-f3d996f184c4" />


