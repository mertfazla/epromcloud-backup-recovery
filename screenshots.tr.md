# E-Cloud Agent ekranları

**Türkçe** · [English](screenshots.md)

[Proje özeti](README.tr.md) · [Teknik inceleme](technical-case-study.tr.md)

Dört ekran E-Cloud Agent 1.2.4’ün çalışan React arayüzünden alındı. Veritabanları, dosya yolları, saatler ve aktarım durumu örnek Electron yanıtlarıyla verildi. İki galeride aynı değerler ve kadraj kullanıldı.

## SQL Server planları

- **Ayrı zamanlama** · ERP, depo ve üretim veritabanlarının çalışma saatleri, saklama sınırları ve son yedek zamanları tek tabloda.

![SQL Server planları ve saklama sınırları](assets/agent-sql-schedules.png)

## Dosya gezgini ve tarihli sürümler

- **Klasörde gezinme** · Ajanın Paylaşılanlar ekranında alt klasörler ve dosya adına göre arama var. Örnek **Finans → Ay Sonu** klasörünü gösteriyor.
- **Sürüm seçimi** · Açılan çalışma kitabının üç tarihli kopyası ve her kopyanın indirme işlemi aynı tabloda görünüyor.

![E-Cloud Agent dosya gezgini ve çalışma kitabının tarihli sürümleri](assets/agent-file-explorer.png)

## Depolama durumu

- **Kapasite** · Kurgusal hesapta 300 GB kotanın 112,4 GB’ı dolu. Üç izlenen klasörün dosya sayısı ve dosya türleri de ekranda.

![Depolama kotası, kullanılan alan ve dosya türleri](assets/agent-overview.png)

## Aktarım kuyruğu

- **İş durumu** · Bir bekleyen, bir süren ve bir başarısız aktarım var. Aktif iş 26 parçadan 18’ine ulaşmış.

![Ajan durum paneli ve parça ilerlemesi](assets/agent-transfer-queue.png)

Şirket içi yönetim konsolu, portal ve geri yükleme sihirbazı ürün dokümantasyonuna dayanarak açıklanıyor. [Teknik inceleme](technical-case-study.tr.md)
