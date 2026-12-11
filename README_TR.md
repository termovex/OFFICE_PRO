# OFFICE PRO – Android APK projesi

Bu klasör, OFFICE PRO filo yönetimi prototipini Android uygulaması olarak paketleyen Android Studio/Gradle projesidir. GitHub Actions ile APK derleyebilir.

## GitHub üzerinden APK alma
1. ZIP dosyasını bilgisayarınıza çıkarın.
2. GitHub'da yeni ve boş bir repository oluşturun (ör. `office-pro-android`).
3. Bu klasörün **içindeki tüm dosya ve klasörleri** repository'nin ana dizinine yükleyin. `.github` klasörünün de yüklendiğini kontrol edin.
4. GitHub'da **Actions** sekmesine girin.
5. Soldan **OFFICE PRO APK oluştur** iş akışını seçin.
6. **Run workflow** düğmesine basın.
7. İşlem tamamlanınca ilgili çalışmanın sayfasında **Artifacts** bölümünden `OFFICE-PRO-debug-apk` dosyasını indirin.
8. ZIP'i açın. İçindeki `app-debug.apk` dosyasını Android tabletinize gönderip kurun. İlk kurulumda Android, bu kaynaktan uygulama yüklemeye izin vermenizi isteyebilir.

`main` dalına her push yapıldığında da otomatik derleme başlar.

## Android Studio ile açma
Bu klasörü Android Studio'da **Open** ile açın. Gradle JDK olarak Java 17 seçin. Gradle senkronizasyonundan sonra `app > build > Build Bundle(s) / APK(s) > Build APK(s)` yolunu kullanın.

## Uygulama bilgileri ve mevcut sınırlar
- Paket: `com.officepro.fleet`
- Sürüm: `1.0.0` (ilk debug derlemesi)
- Minimum Android: 10 (API 29)
- Araç kayıtları cihazdaki WebView yerel depolamasında tutulur; uygulama verileri temizlenirse veya uygulama kaldırılırsa yedek alınmamış kayıtlar kaybolabilir.
- JSON yedek dışa aktarma ve geri yükleme ile CSV dışa aktarma Android'e uyarlandı. Dosyalar `İndirilenler/OFFICE PRO` klasörüne kaydedilir.
- Bulut senkronizasyonu bu sürümde henüz bağlı değildir. Bir sunucu/veritabanı ve kullanıcı girişi eklenmesi gerekir.
- Yaklaşan bakım/sigorta bildirimleri için yerel Android bildirim servisi henüz eklenmedi; ekrandaki kayıt/uyarı takibi çalışır, fakat uygulama kapalıyken zamanlanmış bildirim garantisi yoktur.
- Bu workflow imzasız debug APK üretir; Play Store yayını için ayrıca imzalı release yapılandırması gerekir.
