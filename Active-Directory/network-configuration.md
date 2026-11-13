## Windows Server-də şəbəkə parametrlərinin tənzimlənməsi
Powershell-i administrator kimi açaraq aşağıdakı command ilə hostname dəyişirik:

```
Rename-Computer -NewName "DC01" -Restart
```

<img width="661" height="205" alt="image" src="https://github.com/user-attachments/assets/5148f765-3ca0-44a3-86ee-5327906a27db" />

Static IP konfiqurasiyası:

win+R > ncpa.cpl,daha sonra network adapter seçərək dəyişikləri edirik.

<img width="456" height="550" alt="image" src="https://github.com/user-attachments/assets/c4f5ebc2-4c50-4494-8e9c-60f0ccecd5f9" />


<img width="824" height="522" alt="image" src="https://github.com/user-attachments/assets/efe41b59-c505-490b-a96d-3b165aaa34b3" />
