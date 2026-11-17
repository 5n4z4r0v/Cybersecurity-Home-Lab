## Windows 10 Network Configuration
Komputerin hostname-in dəyişdirilməsi:
```
Rename-Computer -NewName "CLIENT01" -Restart
```

Şəbəkə parametrləri:
| Parameter | Value |
|-----------|-------|
| IP Address | 10.10.10.130 |
| Subnet Mask | 255.255.255.0 |
| Gateway | 10.10.10.1 (pending pfSense) |
| DNS Server | 10.10.20.10 (DC01) |
