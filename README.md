# Sea Explorer Auto Player — ilk Android prototipi

Bu proje Sea Explorer oyununun kendisini değiştirmez. Ayrı bir yardımcı uygulamadır.

## Şu an çalışan/amaçlanan kapsam
- Android erişilebilirlik servisi üzerinden kullanıcı düğmesine basınca kısa sürükleme testi.
- Android MediaProjection izin akışının başlatılması.
- Mevcut oyuna, level'a veya oyun verilerine müdahale etmez.

## Henüz eklenmeyenler
- Gerçek zamanlı ekran karelerini ImageReader ile alma.
- Coin/engel/oksijen nesne algılama.
- Akıllı rota seçimi ve otomatik sürekli oynama.
- Otomatik oyun sonu/yeniden başlatma.

Bu nedenle bu sürüm otomatik coin toplayıcı değildir; ilk teknik iskelettir.

## Derleme
Android Studio'da bu klasörü aç. Android SDK 35 ve JDK 17 kurulu olmalı. Gradle senkronizasyonundan sonra `app` > `assembleDebug` çalıştır. APK:
`app/build/outputs/apk/debug/app-debug.apk`

## İlk test
1. Uygulamayı yükle ve aç.
2. “Erişilebilirlik iznini aç” ile servisi etkinleştir.
3. Oyunu açmadan önce uygulamaya dönüp “Sürükleme testini başlat” düğmesine bas.
4. Test hareketi ekranın alt-orta bölgesinde kısa bir sağ-sol sürükleme yapar. Önce güvenli bir ekranda dene.

Ekran yakalama izni Android'in standart onay penceresiyle verilir. Bu izin ekran görüntülerinin okunması için gereklidir.
