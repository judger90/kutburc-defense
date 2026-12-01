# KUTBURC Defense

Türk tarih ve coğrafyasından esinlenen, bilim kurgu mekaniklerini koruyan 2D kule savunma oyunu. Yatay mobil ekran için tasarlandı. Kule, düşman, kale ve arazi görselleri Godot çizim API'siyle üretilir.

## Godot sürümü ve açma

Proje Godot 4.x uyumlu, GL Compatibility renderer ile yapılandırılmıştır. Godot Project Manager'da **Import** seçip bu klasördeki `project.godot` dosyasını aç. Çalıştırmak için F6 (ana sahne) veya F5 (proje) kullan.

## İçerik

- Dört farklı rota ve arazi: Ötüken Orman Yolu, Orhun Vadisi, Demirdağ Geçidi ve Kızıl Elma Anadolu Kale Yolu.
- Harita temasına uygun orman, dağ, yazıt ve kale siluetleri; kule kurulumunu engelleyen arazi engelleri.
- Her cephede 16 dalga; her dördüncü dalgada baş düşman. Dalgalar arası beş saniyelik geri sayım sonunda yeni dalga otomatik başlar. İstersen **Hemen Başlat** ile beklemeyi atla.
- Rastgele Sefer: her oyunda rastgele harita ve Yumuşak, Dengeli, Zor veya Destansı zorluk seçilir.
- Sonsuz Mod: rastgele haritada dalgalar durmadan gelir; düşmanların canı ve hızı, dalgalar ilerledikçe artar.
- Sonsuz Mod rekoru ile ilk 10 sefer skoru yerel oyuncu profilinde saklanır; skor düşman imhaları ve tamamlanan dalgalardan birikir.
- Dört rolü belirgin kule: Yay Kulesi (dengeli tek hedef), Ayaz Kulesi (buzla yavaşlatma), Yıldırım Kulesi (zincirleme hasar), Gürbüz Kulesi (alan hasarı).
- Yay Kulesi ok atar ve isabette küçük ok parçaları saçar; Yıldırım Kulesi Tesla bobini görünümünde hafif elektrik kıvılcımları üretir; Gürbüz Kulesi mancınık gibi kavisli taş mermi fırlatır.
- Beş düşman sınıfı, dalgalar ilerledikçe artan düşman sayısı ve dayanıklılığı, kule yükseltme ve satış, nadir Elmas ve kalıcı yükseltmeler.
- Buz kristali, yıldırım dalları, alan patlaması, baş düşman uyarısı ve dalga bildirimleri.
- Profil ve ayarlar `user://profile.cfg` konumunda saklanır.

## Kontroller

1. Sefer Haritası'ndan bir cephe seç veya **Rastgele Sefer** başlat.
2. Alt panelden kule seçip yolun dışındaki boş bir alana dokun.
3. Kuleye dokunarak yükselt veya sat.
4. İlk dalgayı hazır olduğunda başlat; sonraki dalgalar beş saniye sonra kendiliğinden başlar. Beklemeden geçmek için **Hemen Başlat** düğmesine bas.
5. Duraklat düğmesi veya Android geri tuşu oyunu duraklatır.

Sonsuz Mod, Sefer Haritası ekranındaki ayrı düğmeden başlatılır. Kale düştüğünde toplam skor, ulaşılan dalga ve imha edilen düşmanlar rekor tablosuna kaydedilir. Rekor tablosu cihazdaki `user://profile.cfg` dosyasında tutulur.

Kuleler düşman yolunun 64 dünya birimi yakınına kurulamaz; rota açık kalır.

## Android'e dışa aktarma

1. Kullandığın Godot sürümünün export templates paketini kur.
2. **Project > Export** içinden Android profili ekle; Godot'un Android export ayarlarında JDK ve Android SDK yollarını belirt.
3. AAB için Android profilinde **Gradle Build** seçeneğini aç ve Project > Install Android Build Template ile Gradle şablonunu kur.
4. Yayınlamadan önce uygulama kimliğini, imzalama keystore'unu ve mağaza metinlerini ayarla.

Bu proje kaynak dosyalarını içerir; hazır APK/AAB içermez.

## Reklam ve mağaza bağlantısı

Dalga sırasında reklam gösterilmez. Seyrek geçiş ve ödüllü reklam mantığı `scripts/ads_service.gd` içindedir. Canlı reklam ve Elmas satışı için ilgili Android reklam/Google Play Billing eklentilerinin bağlanması gerekir; projeye sahte ödeme veya SDK eklenmemiştir.

## Proje dosyaları

```text
Main.tscn                 Ana sahne
scripts/main.gd           Ekranlar, çizim ve kule savunma simülasyonu
scripts/ads_service.gd    Reklam adapter noktası
scripts/store_service.gd  Elmas mağazası adapter noktası
assets/logo.svg           KUTBURC Defense logosu
assets/app_icon.svg       Uygulama simgesi
assets/*.wav              Özgün ortam müziği ve oyun sesleri
```
