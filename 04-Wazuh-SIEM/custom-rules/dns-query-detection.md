## Custom Wazuh DNS Detection Rule
İlk qaydamız DNS sorğularını aşkarlayacaq. Test zamanı example.com domeninə DNS sorğusu göndərəcəyik və Wazuh-un xüsusi alert yaratmasını yoxlayacağıq.


Əvvəlcə mövcud konfiqurasiya faylının backup-ını yarat:
```
sudo cp /var/ossec/etc/rules/local_rules.xml \
/var/ossec/etc/rules/local_rules.xml.bak
```

Mövcud XML strukturunu saxla. Fayldakı </group> bağlanışından əvvəl aşağıdakı qaydanı əlavə et:
```
<group name="windows,sysmon,dns,">

  <rule id="100100" level="5">
    <field name="win.system.eventID">^22$</field>
    <field name="win.eventdata.queryName">^example\.com$</field>
    <description>Custom Detection: DNS query to example.com detected on $(agent.name)</description>
    <group>sysmon,dns_query,</group>
  </rule>

</group>
```

Wazuh Manager konfiqurasiyasını yoxlayaq:
```
sudo /var/ossec/bin/wazuh-analysisd -t
```

Manager-i yenidən başladaq:
```
sudo systemctl restart wazuh-manager
```
