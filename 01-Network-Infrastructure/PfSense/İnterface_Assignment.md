## PfSense Interface təyini
Bizim lab-da PfSense-in 5 interfeysi olacaq:


1.WAN - Internete çıxışı təmin edir. DHCP Enabled

2.LAN - 10.10.10.1

3.MANAGEMENT - 10.10.30.1

4.Server - 10.10.20.1

5.Testing - 10.10.50.1


PfSense VM-a network adapterlərin əlavə edilməsi:

```
1.Edit **virtual machine settings** aç.
2.Sol tərəfdə **Network Adapter** bölməsinə keç.
3.Hər adapteri aşağıdakı kimi təyin et.
```
<img width="391" height="427" alt="image" src="https://github.com/user-attachments/assets/1bb83163-e634-4aca-a5d7-3ae84de47167" />

Hər bir şəbəkəni daha öncə VMware-də yaratmışdıq.

### MAC ünvanlara görə adapterlərin müəyyən edilməsi

<img width="726" height="139" alt="image" src="https://github.com/user-attachments/assets/68f12cee-c3c8-4d96-bbf1-483b0added2c" />

**VM-də adapterin MAC addresini öyrənmək üçün hər bir adaptri seçib advanced bölməsinə keçirik.**

| MAC | VM Adapter  | FW interfeys | 
|-----|-------------|--------------|
| 00:0C:29:3D:F6:64 | Management | em1 |
| 00:0C:29:3D:F6:6E | Server | em2 |
| 00:0C:29:3D:F6:78 | Testing | em3 |
| 00:0C:29:3D:F6:82 | LAN | em4 |
