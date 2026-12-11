# OFFICE PRO – İlk sürüm (Filo Yönetimi)

Bu paket, Android tabletlerde kullanılmak üzere hazırlanmış çevrimdışı çalışabilen bir PWA prototipidir.

## İçerik
- Araç ekleme, düzenleme ve silme
- Plaka, marka/model, yıl, şasi, kilometre, sürücü bilgileri
- Trafik sigortası, kasko, muayene, bakım, lastik, akü ve özel tarih takibi
- 30 gün içinde yaklaşan ve gecikmiş işlemlerin gösterimi
- Bildirim izni verildiğinde hatırlatma bildirimi denemesi
- JSON yedekleme / geri yükleme
- Excel'de açılabilen CSV dışa aktarma
- Yerel tarayıcı depolaması ve çevrimdışı önbellek

## Android tablette kurulum
PWA'nın ana ekrana kurulabilmesi için dosyalar HTTPS destekleyen bir web sunucusunda yayınlanmalıdır.
1. `index.html`, `manifest.webmanifest` ve `sw.js` dosyalarını HTTPS destekleyen bir hostinge yükleyin.
2. Android tablette Chrome ile adresi açın.
3. Menüden "Ana ekrana ekle" veya "Uygulamayı yükle" seçeneğini kullanın.

Bilgisayarda test için klasörde bir terminal açıp `python -m http.server 8080` çalıştırın. Aynı ağdaki cihazlardan erişim için bilgisayarın yerel IP adresini kullanın. Bu yerel test adresi PWA kurulumunda HTTPS gereksinimini karşılamaz.

## Önemli sınırlar
- Bu ilk paket bir APK değildir; kurulabilir web uygulaması (PWA) prototipidir.
- Kayıtlar cihazın tarayıcı alanında tutulur. Tarayıcı verileri silinirse kayıtlar kaybolabilir; düzenli JSON yedeği alın.
- Bulut eşitlemesi bu sürümde henüz etkin değildir. Gerçek çoklu cihaz senkronizasyonu için bir bulut veritabanı, kullanıcı girişi ve güvenlik kuralları yapılandırılmalıdır.
- Tarayıcı kapalıyken zamanlanmış bildirimler Android'in pil ve tarayıcı politikalarına bağlıdır. Kesin ve güvenilir arka plan bildirimleri için sonraki aşamada yerel Android APK + WorkManager + bildirim kanalı kullanılmalıdır.

## Sonraki geliştirme adımı
Bulut hesabı/sağlayıcısı seçildikten sonra kimlik doğrulama, güvenli eşitleme, çakışma yönetimi ve belge/fotoğraf yükleme eklenebilir.
