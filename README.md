# SOAR | Güvenlik alarmlarından otomatik vaka oluşturma

Wazuh’un dosya değişikliği alarmlarını n8n ile işleyip VirusTotal sonuçlarıyla birleştiren ve DFIR-IRIS’te incelemeye hazır vaka kayıtları oluşturan bir SOAR laboratuvar projesi.

## Çözülen problem

Bir dosya değiştiğinde analistin dosya özetini bulması, tehdit istihbaratı sorgusu yapması ve bulguları vaka kaydına aktarması gerekir. Bu projede bu adımları tek bir iş akışında otomatikleştirdim. Böylece analist dosya yolu, uç nokta, alarm kuralı ve sorgu sonucunu aynı vaka üzerinden inceleyebilir.

## İş akışı

```mermaid
flowchart TD
    A[Wazuh dosya bütünlüğü alarmı] -->|HTTP POST ve JSON| B[n8n Webhook]
    B --> C[Dosya özeti ve olay bilgilerinin ayrıştırılması]
    C --> D[VirusTotal API sorgusu]
    D --> E[Tehdit skoru ve HTML olay özeti]
    E --> F[DFIR-IRIS vaka oluşturma ve alarm ilişkilendirme]
```

n8n, Wazuh alarmından MD5, SHA-1 ve SHA-256 değerlerini, dosya yolunu, ajan adını ve kural açıklamasını çıkarır. VirusTotal sorgusunda dosyanın özet değeri kullanılır. Akış, sorgu sonucunu alarm bilgileriyle birleştirerek vaka zaman çizelgesine aktarır.

![n8n iş akışı ve çalıştırma geçmişi](screenshots/akis.png)

## Laboratuvar sonuçları

| Test girdisi | Gözlenen sonuç |
| --- | --- |
| EICAR test dosyası | Wazuh seviye 7 alarm üretti. VirusTotal sorgusunda 65 zararlı tespiti raporlandı. DFIR-IRIS’te 4 numaralı vaka `MALICIOUS` etiketiyle açıldı. |
| deneme.txt | DFIR-IRIS’te `CLEAN / UNKNOWN` etiketiyle vaka açıldı. |

EICAR, güvenlik araçlarının tepkisini sınamak için kullanılan bir test dosyasıdır. İkinci senaryodaki ortak etiket dosyanın güvenli olduğunu kanıtlamaz. Sonraki geliştirme adımı, bilinmeyen dosyaları ayrı bir inceleme kuyruğuna yönlendirmektir.

### DFIR-IRIS vaka zaman çizelgesi

![EICAR testine ait olay özeti ve VirusTotal sonuçları](screenshots/vaka.png)

### İki senaryonun vaka listesinde karşılaştırılması

![Otomatik oluşturulan vakalar](screenshots/liste.png)

## Geliştirme ve kapsam

İlk çalıştırmalardaki veri eşleştirme hatalarını n8n yürütme günlüklerinden inceleyerek giderdim. Başarılı iki çalıştırmada n8n sırasıyla 961 ms ve 578 ms süre kaydetti. Bu ölçümler yalnızca ilgili çalıştırmalara aittir.

Bu çalışma alarmın alınmasından vaka kaydının oluşturulmasına kadar olan süreci kapsar. Nihai müdahale kararı analiste aittir. Bu belge tasarımı ve test bulgularını açıklar. Çalıştırılabilir n8n iş akışı için ayrıca dışa aktarılmış JSON dosyası gerekir.
