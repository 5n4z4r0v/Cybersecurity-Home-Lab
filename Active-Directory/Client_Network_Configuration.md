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

<img width="581" height="214" alt="image" src="https://github.com/user-attachments/assets/84b625cb-10ba-4ec4-b2ea-66f0a002db9c" />
