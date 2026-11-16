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
| Minimum password length |	12 characters |
| Password must meet complexity requirements	| Enabled |
| Store passwords using reversible encryption |	Disabled |
