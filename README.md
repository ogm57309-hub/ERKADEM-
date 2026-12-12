# ERKADEMI – AGS Hazırlık

Bu depo, ERKADEMI web prototipini Capacitor ile Android APK olarak derlemek için hazırlanmıştır.

## GitHub ile APK oluşturma

1. Bu ZIP dosyasını açın.
2. GitHub'da yeni bir repository oluşturun (ör. `erkademi-ags`).
3. ZIP içindeki dosya ve klasörleri repository'nin kök dizinine yükleyin.
4. `Actions` sekmesine girin.
5. `Build ERKADEMI APK` iş akışını seçip `Run workflow` düğmesine basın. `main` dalına push yapıldığında da otomatik çalışır.
6. İşlem tamamlanınca workflow çalışmasının altındaki `Artifacts` bölümünden `erkademi-debug-apk` dosyasını indirin.
7. ZIP içinden `app-debug.apk` dosyasını Android telefona aktararak kurun.

## Notlar
- Bu workflow test amaçlı imzasız olmayan? **debug imzalı** APK üretir; Android cihazda test kurulumu içindir.
- Google Play dağıtımı için ayrıca release keystore ile imzalama ve mağaza gereksinimleri gerekir.
- İlk prototipteki ders anlatımları ve sorular örnek içeriktir; resmî ÖSYM soruları değildir. Gerçek sınav kapsamı, ilgili yılın resmî kılavuzuna göre güncellenmelidir.
- Uygulama verileri şu an cihazın yerel tarayıcı/WebView depolamasında tutulur.
