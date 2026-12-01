# E-Cloud teknik incelemesi

**Türkçe** · [English](technical-case-study.md)

[Proje özeti](README.tr.md) · [Uygulama ekranları](screenshots.tr.md)

## Korunan iş yükü

Windows sunucularında ERP ve stok veritabanları, bilgisayarlarda ise ortak belgeler bulunabilir. BT ekibi hangi cihazların korunduğunu, son yedeğin ulaşıp ulaşmadığını ve yanlışlıkla silme, sunucu arızası veya fidye yazılımı sonrasında hangi kopyadan dönülebileceğini takip eder.

## Belgelenen ürün mimarisi

```mermaid
flowchart LR
    agent["Windows ajanı<br/>Disk imajı, dosya sürümleri, veritabanı"]
    server["Şirket içi E-Cloud Sunucusu<br/>Plan, yedek kabulü ve web konsolu"]
    local["Sunucu diski<br/>Yerel kurtarma"]
    nas["NAS<br/>Depo ve okunabilir kopyalar"]
    cloud["Şifreli şirket dışı kopya"]
    portal["Yönetim portalı<br/>Cihazlar, lisanslar, bulut indirmeleri"]

    agent --> server
    server --> local
    server --> nas
    server -->|"Bağımsız bulut planı"| cloud
    cloud --> portal
```

- **Windows’ta kayıt** · Windows hizmeti açık bir kullanıcı oturumuna bağlı çalışmaz. İlk yedek tam VHDX imajıdır. Sonraki işler NTFS değişikliklerini kullanarak değişen blokları toplar. VSS, açık birimlerin ve kilitli dosyaların okunmasını destekler. Sunucuya ulaşılamadığında dosya sürümleri yerelde bekleyebilir. [Sunucu ve bilgisayar yedekleme](https://www.epromcloud.com/sunucu-yedekleme) · [Ürün özellikleri](https://www.epromcloud.com/ozellikler)
- **Veritabanına göre koruma** · Güncel ürün SQL Server için `COPY_ONLY`, checksum ve isteğe bağlı `RESTORE VERIFYONLY` belgeliyor. PostgreSQL için özel biçimli dışa aktarım ve `pg_restore` ile okuma doğrulaması belgeliyor. Çalışma sıklığı ve saklama veritabanına göre seçilebiliyor. Boş alan denetimi, yeniden deneme, kademeli saklama ve ayrı bir hedefte kurtarma denemesi de belgeleniyor. [Veritabanı yedekleme](https://www.epromcloud.com/veritabani-yedekleme)
- **Sunucu üzerinden depolama** · Şirket içi sunucu yedekleri alır, parça kimliklerini doğrular ve yinelenen içeriği tekilleştirir. Yerel disk veya NAS’a yazma yetkisi sunucu tarafındadır. NAS’ta doğrudan açılabilen dosya ve veritabanı kopyaları için NAS erişim kuralları geçerlidir. [Kurulum ve veri akışı](https://www.epromcloud.com/nasil-calisir) · [NAS ve yerel depo](https://www.epromcloud.com/nas-yedekleme)
- **Bağımsız şirket dışı kopya** · Üretici, saklanan parçalar için AES-256-GCM, sunucuda anahtar koruması için Windows DPAPI ve bulut kopyasının dosya tanımlayıcıları için şifreleme belgeliyor. Bulut aktarımının zamanlaması ve saklama süresi yerel depodan ayrı ayarlanabiliyor. Kesintiden sonra aktarım sürdürülebiliyor. [Bulut yedekleme](https://www.epromcloud.com/bulut-yedekleme) · [3-2-1 yedekleme](https://www.epromcloud.com/blog/3-2-1-yedekleme-kurali-nedir)
- **Merkezi işletim** · Varsayılan plan, grup ve cihaz istisnalarıyla yönetim. Ajan kaydı için sunucu keşfi ve BT PIN’i. Geciken işler, kapasite, CSV ve planlı e-posta raporları konsolda, lisans ve bulut kopyalarına erişim portalda. [Merkezi yönetim](https://www.epromcloud.com/merkezi-yedekleme-yonetimi)

## Örnek kurtarma akışı

- **Doğru noktayı seç** · Finans ekibinin ay sonu dosyası üzerine yazılırsa BT ekibi cihazı ve son sağlam tarihi seçer.
- **Kopyayı bul ve doğrula** · Geri yükleme sihirbazından dosya veya klasör bulunur. Doğrulamada SHA-256 kullanılır ve kurtarma gerekçesi kaydedilebilir.
- **Alternatif kopyaya geç** · Belgelenen diğer yollar arasında VHDX’i bağlayarak dosya almak ve şirket içi sunucuya ulaşılamadığında bulut portalından kopyayı almak bulunur. [Geri yükleme](https://www.epromcloud.com/yedekten-geri-yukleme) · [Olay sonrası kurtarma](https://www.epromcloud.com/fidye-yazilimi-korumasi)

## Yerel kaynaklarda incelenen uygulama

| Katman | İncelenen işleyiş |
| --- | --- |
| Windows masaüstü | Electron ana süreci, IPC köprüsü ve React arayüzü. Arka plandaki işlemler yöntem ve olaylar üzerinden arayüze ulaşır. |
| SQL Server | Zamanlanmış veya elle başlatılan işler, veritabanı seçimi, tarihli `.bak` dosyası, iş sonucu ve sayı bazlı saklama. İncelenen yürütücü dosyanın oluştuğunu ve boyutunu kontrol eder. |
| Dosya izleme | Chokidar, tanımlı konumları izler. Dosya yazımının tamamlanması için bekleme süresi uygulanır. Yerel sürüm sınırı ve SQLite kuyruğu ayrı tutulur. |
| Aktarım ve geri bildirim | Kuyruk işleyicisi ve yeniden deneme servisi parçalı aktarımı yürütür. Kuyruk toplamları ve parça ilerlemesi Electron köprüsünden arayüze yansır. |
| Web | Next.js ve React ile dosya gezgini ve kapasite görünümü. İncelenen sunucu kodunda dosya aktarımı, iş kayıtları ve TrueNAS depolama bilgisi entegrasyonu bulunur. |

**Yedek üretimi ve aktarım neden ayrı?** Zamanlayıcı yerel yedek dosyasını oluşturur. İzlenen konumlarda aktarım kuyruğu, dosyanın uygun olduğunda gönderilmesini takip eder. Bu sayede operatör dosyanın cihazda oluşturulduğunu ve aktarımın hangi aşamada olduğunu ayrı ayrı görebilir.

**Ajanın dosya gezgini.** Paylaşılanlar görünümü, kayıtlı dosya yollarını açık klasöre göre süzer ve bir alt seviyedeki klasörleri bu yollardan çıkarır. Aynı dosyaya ait kayıtlar tarihli sürümler olarak bir araya getirilir. İndirme seçildiğinde o sürümün bilgisi Electron köprüsüne iletilir. Yerel denemede klasörler arası geçiş, arama ve seçilen sürümün indirme isteği doğrulandı.

## Yerel doğrulama

- **Arayüz** · E-Cloud Agent 1.2.4’ün yerel React derlemesi, örnek Electron mesajlarıyla tarayıcıda çalıştırıldı. Zamanlama listesi, klasör sürümleri, kapasite ve 18/26 parça ilerlemesi kontrol edildi.
- **Görseller** · Aynı senaryo ve kadraj, Türkçe ve İngilizce olarak çekim ortamında yerelleştirildi. İngilizce etiketler portföy çekimi içindir.
- **Doğrulama sınırı** · Canlı veritabanı yedekleme, NAS veya bulut aktarımı ve geri yükleme bu yerel koşunun kapsamı dışındaydı. VHDX, PostgreSQL, merkezi konsol ve sihirbazın güncel yetenekleri ürün dokümantasyonuna dayanıyor.

[Ürün sitesi](https://www.epromcloud.com/) · [Eprom Yazılım ürün sayfası](https://www.epromyazilim.com/yazilimlarimiz/e-cloud)
