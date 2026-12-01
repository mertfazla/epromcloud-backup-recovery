# E-Cloud | Windows Yedekleme ve Kurtarma

**Türkçe** · [English](README.md)

E-Cloud, Windows sunucularını, iş istasyonlarını ve iş verilerini korur. Windows ajanı yedekleri oluşturur, şirket içi E-Cloud Sunucusu yerel disk ve NAS depolarını yönetir. Ayrı zamanlanan şirket dışı kopya da alternatif bir kurtarma yolu sağlar.

[Ekran galerisi](screenshots.tr.md) · [Mimari ve teknik inceleme](technical-case-study.tr.md) · [Ürün sitesi](https://www.epromcloud.com/)

## Yedekleme ayarından aktarım takibine

Örnek senaryoda E-Cloud Agent üzerinden üç SQL veritabanı ve üç izlenen klasör yönetiliyor.

### 1. SQL Server yedeklerini planla

- **Veritabanına özel plan** · ERP, depo ve üretim veritabanlarının çalışma saatleri ve saklama sınırları ayrı. Operatör gerektiğinde bir işi elle başlatabiliyor.
- **Yedek dosyası** · İncelenen ajan, hedef klasöre tarihli bir `.bak` dosyası yazıyor. Dosyanın oluştuğunu ve içeriğinin boş olmadığını kontrol ediyor.
- **Operatör ekranı** · Hedef klasör, çalışma saatleri, saklanacak yedek sayısı ve son yedek zamanı aynı tabloda.

![E-Cloud Agent SQL Server planları, saklama sınırları ve son yedekler](assets/agent-sql-schedules.png)

- **Örnek plan** · Depo veritabanı 03.15’te yedekleniyor ve son 14 yedek saklanıyor. ERP ve üretim işleri farklı saatlerde çalışıyor.

### 2. Dosya gezgininden gereken sürümü bul

- **Klasöre özel saklama** · Operatör hangi dosya veya klasörlerin izleneceğini ve kaç sürüm tutulacağını seçiyor. Örnekte finans için 7, depo için 14, teknik belgeler için 5 sürüm saklanıyor.
- **Dosya gezgini** · Ajanın Paylaşılanlar bölümünde yedeklenen klasör ve alt klasörler açılabiliyor. Dosya adına göre arama yapılabiliyor. Bir dosya açıldığında sürümleri, yükleme tarihleri ve her sürüm için indirme işlemi gösteriliyor.

![E-Cloud dosya gezgininde ay sonu mutabakatının üç tarihli sürümü](assets/agent-file-explorer.png)

- **Örnek** · Finans → Ay Sonu klasöründe aynı çalışma kitabının üç kopyası görünüyor. Operatör indirmek istediği kopyayı tarihe göre seçebiliyor.

### 3. Yedek oluşturulduktan sonra aktarımı takip et

- **Ayrı aktarım kuyruğu** · Gönderime uygun dosyalar SQLite kuyruğuna alınır. Böylece bekleyen işler ve yeniden deneme durumu yerelde saklanır.
- **İlerleme ve hata takibi** · Durum panelinde depolama kullanımı, bekleyen işler, aktarım ilerlemesi ve hatalar görünür. Operatör cihazda oluşan yedeğin başka konuma aktarılıp aktarılmadığını buradan takip edebilir.

![Depolama ve aktarım panelinde 26 parçadan 18’inin tamamlandığı örnek](assets/agent-transfer-queue.png)

- **Yerelde doğrulananlar** · Üç yedekleme planı, klasörlere özel sürüm sınırları ve bir bekleyen, bir süren, bir başarısız iş içeren örnek kuyruk arayüzde görüntülendi. Aktif iş **26 parçadan 18’inin** tamamlandığını gösterdi. [Doğrulama ayrıntıları](technical-case-study.tr.md#yerel-doğrulama)

## Ürün özellikleri

### Windows ve veritabanı yedekleme

- **Windows disk imajı** · Windows hizmeti ilk VHDX imajını alır. Sonraki işlerde değişen blokları izler. VSS, çalışan birimlerin ve kilitli dosyaların yedeklenmesini destekler.
- **Dosya ve klasör sürümleri** · Önceki kopyalar belirlenen sayıda saklanır. Bağlantı kesildiğinde sürümler geçici olarak cihazda tutulabilir.
- **SQL Server ve PostgreSQL** · Güncel ürün ayrı planlar, doğrulama, boş alan denetimi, otomatik yeniden deneme ve sayı bazlı veya kademeli saklama belgeliyor. [Veritabanı yedekleme](https://www.epromcloud.com/veritabani-yedekleme)

### Depolama ve şirket dışı kopya

- **Şirket içi sunucu ve NAS** · E-Cloud Sunucusu yedekleri alıp yerel disk veya NAS hedeflerine yazar. Belgelenen kurulumda NAS yazma yetkisi sunucuda tutulur.
- **NAS’ta doğrudan okunabilir kopyalar** · Seçili dosya ve veritabanı çıktıları NAS erişim kuralları altında açılabilir dosyalar olarak saklanabilir.
- **Şifreli bulut kopyası** · Parçaların ve dosya tanımlayıcılarının şifrelenmesi, tekilleştirme, kesintiden sonra devam, bağımsız zamanlama ve saklama politikası belgeleniyor. [Depolama ve kurulum](https://www.epromcloud.com/nasil-calisir) · [Bulut yedekleme](https://www.epromcloud.com/bulut-yedekleme)

### Merkezi yönetim ve kurtarma

- **Cihaz kaydı ve planlar** · Sunucu keşfi ve BT PIN’iyle cihaz eklenir. Varsayılan plan, grup planı ve cihaz istisnaları tanımlanabilir.
- **İş ve kapasite takibi** · Geciken ya da başarısız işler, kapasite eğilimleri, CSV çıktıları ve zamanlanmış e-posta raporları izlenebilir. Portal lisansları, cihazları ve bulut kopyalarını gösterir.
- **Tarihli noktadan kurtarma** · Cihaz ve yedek tarihi seçilir. Dosya veya klasör geri alınabilir ve geri gelen dosya SHA-256 ile doğrulanabilir. VHDX bağlama ve yerel sunucuya ulaşılamadığında bulut kopyasından kurtarma da belgeleniyor. [Merkezi yönetim](https://www.epromcloud.com/merkezi-yedekleme-yonetimi) · [Geri yükleme](https://www.epromcloud.com/yedekten-geri-yukleme)
