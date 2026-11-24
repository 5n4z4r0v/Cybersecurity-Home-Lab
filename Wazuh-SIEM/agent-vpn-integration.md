## Wazuh Agent Integration over VPN
Məqsədimiz Windows cihazlardan gələn təhlükəsizlik hadisələrinin public internet əvəzinə WireGuard VPN vasitəsilə Wazuh Manager-ə ötürülməsidir.


<img width="947" height="489" alt="image" src="https://github.com/user-attachments/assets/6fbd2462-45b9-48f4-8602-4019c4bc53a2" />

Əsas portlar:
- 1514/TCP — Wazuh Agent ilə Manager arasında hadisə və məlumat mübadiləsi.
- 1515/TCP — Agent enrollment (qeydiyyat).
- 55000 - server API
- 9200 - Indeksatorla əlaqə üçün
