Wazuh açıq mənbəli (open-source) SIEM (Security Information and Event Management) və XDR (Extended Detection and Response) platformasıdır. 

**Əsas Funksiyaları aşağıdakılardır:**

**Log Analizi və Toplama:** Sistemlərdən (Windows Event Logs, Linux syslog, firewall, veb server və s.) gələn loqları real vaxtda toplayır, analiz edir və qaydalara (rules) əsasən alert-lər yaradır.

**FIM (File Integrity Monitoring):** Kritik sistem fayllarında və Windows Registry-də baş verən dəyişiklikləri (yaradılma, silinmə, icazə dəyişikliyi) izləyir.

**Zəifliklərin Aşkarlanması (Vulnerability Detection):** Endpoint-lərdə quraşdırılmış proqram təminatlarını və ƏS versiyalarını CVE bazaları ilə müqayisə edərək mövcud boşluqları tapır.

**SCA (Security Configuration Assessment):** Sistem konfiqurasiyalarını CIS Benchmark kimi təhlükəsizlik standartlarına qarşı yoxlayır.

**Active Response:** Müəyyən bir təhdid aşkarlandıqda (məsələn, brute-force hücumu) avtomatik tədbir görür — hücumçunun IP ünvanını firewall-da bloklayır və ya zərərli prosesi dayandırır.

**MITRE ATT&CK İnteqrasiyası:** Yaranan alert-ləri avtomatik olaraq MITRE ATT&CK taktika və texnikaları ilə əlaqələndirir.


**Wazuh 4 əsas komponent üzərində qurulub:**
| Komponent | Funksiyası |
|-----------|------------|
| Wazuh Agent | İzlənilən cihazlara (Windows, Linux, macOS) quraşdırılır; loqları toplayıb Server-ə göndərir və Active Response əmrlərini icra edir. |
| Wazuh Server | Agentlərdən gələn məlumatları emal edir, dekoderlər (decoders) və qaydalar (rules) vasitəsilə analiz aparır. | 
| Wazuh Indexer | OpenSearch əsaslı axtarış və indeksləmə mühərrikidir; Server-dən gələn alert-ləri JSON formatında saxlayır. | 
| Wazuh Dashboard | Veb interfeysdir; alert-lərin vizuallaşdırılması, konfiqurasiya idarəetməsi və hesabatların çıxarılması üçün istifadə olunur. |

Daha ətraflı məlumat üçün documentation-dan istifadə edə bilərsiniz: [Wazuh Documentation](https://documentation.wazuh.com/current/user-manual/wazuh-server-cluster/adding-new-server-nodes/all-in-one-deployment.html)
