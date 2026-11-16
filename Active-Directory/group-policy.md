## GPO tətbiqi
GPO (Group Policy Object) – Active Directory-də istifadəçilərə və kompüterlərə mərkəzləşdirilmiş qaydalar tətbiq etməyə imkan verən mexanizmdir.Məsələn, şirkətdə 100 kompüter varsa, hər birində ayrıca password policy qurmaq əvəzinə GPO ilə bunu mərkəzləşdirilmiş idarə edə bilərik.GPO Server Manager-də **Group Policy Management**-dən idarə edilir.

### 1.Password Policy
Əvvəlcə Domain üzrə Parol siyasətində dəyişiklik edək.Bunun **Default Domain Policy**-dən edəcik.

<img width="938" height="651" alt="image" src="https://github.com/user-attachments/assets/6ef07bf8-f78b-40bb-9360-3f8affa8947d" />

Bu yolu izləyirik:
```
Computer Configuration
  → Policies
    → Windows Settings
      → Security Settings
        → Account Policies
          → Password Policy
```
Və parametrləri aşağıdakı kimi təyin edirik:
| Policy | Dəyər |
|--------|-------|
| Enforce password history | 	5 passwords |
| Maximum password age | 90 days |
| Minimum password age	| 1 day |
| Minimum password length |	8 characters |
| Password must meet complexity requirements	| Enabled |
| Store passwords using reversible encryption |	Disabled |

<img width="747" height="270" alt="image" src="https://github.com/user-attachments/assets/2219be6c-776d-4b37-91a2-2a011dfb2977" />

### 2.Account Lockout Policy
Bu Policy istifadəçi hesablarına qarşı brute force hücumlarının qarşısını almaq üçündür.
```
Computer Configuration
  → Policies
    → Windows Settings
      → Security Settings
        → Account Policies
          → Account Lockout Policy
```
Aşağıdakı parametrləri yətin edirik:
| Policy |	Dəyər |
|--------|--------|
| Account lockout threshold	| 5 invalid attempts |
| Account lockout duration	| 15 minutes |
| Reset account lockout counter | after 15 minutes |

İzah:
- 5 dəfə yanlış parol daxil edilərsə hesab bloklanır.
- 15 dəqiqədən sonra hesab avtomatik açılır.
- Yanlış cəhdlərin sayğacı 15 dəqiqədən sonra sıfırlanır.

<img width="839" height="199" alt="image" src="https://github.com/user-attachments/assets/33c704ff-62c9-42fa-b634-df17a6352c62" />

Siyasətlərin DC-a tam oturması üçün:
```
gpupdate /force
```
Siyasətlərə baxmaq üçün:
```
gpupdate /r
```

