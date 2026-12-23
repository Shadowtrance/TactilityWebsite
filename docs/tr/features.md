---
title: "Özellikler"
description: "Tactility'nin sundukları: ESP32 cihazları için uygulamalar, App Hub, Wi-Fi, Bluetooth, mesh ağları, uygulama geliştirme ve sürücü desteği."
toc: true
---

Tactility, ESP32 donanımını gerçek bir işletim sistemine sahip küçük bir bilgisayara dönüştürür: başlatıcı, uygulamalar, ayarlar, dosya yönetimi ve bağlantı özellikleri kullanıma hazır gelir.
Tarayıcınızdan yükleyin, ardından App Hub'dan uygulama ekleyin veya kendi uygulamalarınızı geliştirin.

## Bugün satın alabileceğiniz donanımlarda çalışır {#runs-on-hardware-you-can-buy-today}

LilyGO T-Deck gibi klavyeli el cihazlarından M5Stack Tab5 gibi tabletlere ve çeşitli Guition ve Elecrow panellerine kadar 40'tan fazla cihaz doğrudan desteklenir.
Tam liste için [Desteklenen Cihazlar](tr/supported-devices.md) sayfasına bakın.

- **Kolay kurulum**: Tactility'yi [Web Yükleyici](https://install.tactilityproject.org/?lang=tr) ile cihazınıza yükleyin. Geliştirme araçları gerekmez.
- **Birçok giriş yöntemi**: Dokunmatik ekranlar, klavyeler, iztopları, döner kodlayıcılar ve basit düğmeler çalışır.
- **Grafik arayüzlü veya ekransız**: Tam kullanıcı arayüzünü kullanın ya da cihazı ekran olmadan çalıştırın. Cihazın nasıl açılacağını değiştirebilir ve ihtiyacınız olan uygulamayı otomatik olarak başlatabilirsiniz.

## Birlikte gelen uygulamalar {#apps-included}

Tactility, cihazınızı kullanmak ve keşfetmek için ihtiyaç duyduğunuz uygulamalarla birlikte gelir:

- **Files**: Dahili depolamadaki ve SD karttaki dosya ve klasörlere göz atın; yenilerini oluşturun, kopyalayın ve taşıyın.
- **Terminal**: 256 renk, geri kaydırma ve 4 adede kadar sanal konsol sunan, VT220/xterm uyumlu tam bir terminal. Yerleşik kabuğunda boru hatları (pipe), betik desteği, geçmiş ve Tab ile tamamlama bulunur. Yerel uygulamaları ve kabuk betiklerini doğrudan SD karttan çalıştırır; vi gibi tam ekran uygulamaları da destekler.
- **Mesh**: Herkese açık veya özel kanallarda ya da kişilerinizle sohbet edin.
- **Notes**, **Image Viewer**, **Camera**, **I2C Scanner**, **System Info** ve daha fazlası.
- Wi-Fi, Bluetooth, cihazın görünümü ve çok daha fazlası için **Settings**.

## App Hub {#app-hub}

App Hub ile doğrudan cihaz üzerinden daha fazla uygulama yükleyin. Hesap makinesi, seri konsol, GPIO monitörü, e-kitap okuyucu, yapılacaklar listesi ve Snake, Breakout ve 2048 gibi oyunlar bunlardan bazılarıdır.

## Sizin dilinizi konuşur {#speaks-your-language}

Tactility birçok dile çevrilmiştir ve aksanlı Latin harflerinden Çince, Japonca ve Koreceye kadar çeşitli karakter kümelerini destekler.
Kurulum, ilk açılıştan itibaren sizin dilinizde çalışır.
Kurulum sırasında veya ayarlardan bir dil seçin; dil paketi, gereken yazı tipleriyle birlikte Wi-Fi üzerinden indirilir. Paketi SD karttan da yükleyebilirsiniz.
Uygulamalar da kendi çevirileriyle birlikte gelebilir.

## Güncellemeler {#updates}

Tactility yeni sürümleri denetler ve hazır olduklarında size haber verir.
Desteklenen cihazlarda güncellemeyi Wi-Fi üzerinden indirip yükler, indirilen dosyayı doğrular ve yeni sürümle yeniden başlar.
Diğer cihazlarda güncellemeyi [Web Yükleyici](https://install.tactilityproject.org/?lang=tr) ile yüklersiniz.

## Bağlantı {#connectivity}

- **Wi-Fi**: Bir ağa bağlanın.
- **Bluetooth**: Desteklenen cihazlarda Bluetooth Low Energy.
- **Mesh ağları**: LoRa radyosu olan cihazlarda veya ESP-NOW üzerinden [Meshtastic](https://meshtastic.org) ve [MeshCore](https://meshcore.co.uk) ağlarına katılın.
- **GPS**: Konumunuzu öğrenmek için bir GPS modülü bağlayın; saat de GPS zamanına göre kendini ayarlar.
- **Saat**: Saat dilimini ayarlayın; donanım saati (RTC) veya GPS sayesinde saat hep doğru kalsın.
- **Web paneli**: Cihazınızı tarayıcıdan yönetin. Dosya yükleyip indirin, uygulama kurup çalıştırın ve sistem bilgilerini görüntüleyin.
- **USB**: Bilgisayarınızdan dosya kopyalamak için cihazı USB sürücü olarak kullanın. Bazı cihazlar klavyeler, depolama birimleri ve MIDI cihazları için USB ana bilgisayarı (host) olarak da çalışabilir.

## Kendi uygulamalarınızı geliştirin {#build-your-own-apps}

- **SD kartta uygulamalar**: Grafik arayüzlü veya terminal uygulamaları geliştirin, SD karta kopyalayın ve çalıştırın. Donanım yazılımını yeniden derlemeniz gerekmez.
- **Yalnızca uygulamalar değil**: İndirilebilir uygulama paketleri, açılıştan sonra her zaman kullanılabilen sürücü modülleri veya arka plan hizmetleri içerebilir.
- **LVGL veya doğrudan pikseller**: Tutarlı kullanıcı arayüzleri için [LVGL](https://lvgl.io) kullanın ya da daha da yüksek çizim performansı için pikselleri temel ekran sürücüsüyle doğrudan ekrana gönderin.
- **Wi-Fi üzerinden yükleme**: Uygulamaları bilgisayarınızdan Wi-Fi üzerinden yükleyip çalıştırmak için ayarlardan "Development" özelliğini etkinleştirin. Dosya aktarabilir veya uzak terminal/kabuk da açabilirsiniz.
- **Bilgisayar simülatörü**: Cihaza yükleme yapmadan Linux, macOS veya WSL kurulu Windows üzerinde geliştirin ve test edin. Simülatörde birden fazla cihaz profili vardır; böylece ekran boyutunu ve başlatıcının görünümünü değiştirebilirsiniz.
- Başlamak için [geliştirici belgelerine](https://docs.tactilityproject.org) (İngilizce) bakın.

## Donanım ve sürücüler {#hardware-and-drivers}

Tactility; I2C, SPI ve UART gibi düşük seviyeli protokollerin kullanımını daha kolay ve güvenli hale getirir.
Sürücüler ekran, dokunmatik, klavye, GPS, ses, güç ve daha fazlası için ortak arayüzler kullanır; böylece uygulamalar farklı cihazlarda çalışır.
Cihazlar, aygıt ağaçlarıyla (device tree) tanımlanır; bu da kendi donanımınız için destek eklemeyi kolaylaştırır.

## Gizliliğe saygılı {#privacy-friendly}

Tactility telemetri içermez.
Konum hizmetleri isteğe bağlıdır: Otomatik saat dilimi seçimi gibi özellikler veya konumunuzu kullanan uygulamalar için açabilirsiniz. Yaklaşık (yaklaşık 3 km) ve kesin konum arasında seçim yaparsınız.
Güncellemeler, dil paketleri ve App Hub uygulamaları, Cloudflare üzerinde çalışan Tactility CDN'inden indirilir. Bunun dışında Tactility'nin kullandığı tek üçüncü taraf hizmeti IP ile konum belirlemedir; o da yalnızca konum hizmetleri açıkken kullanılır.

Tactility çöktüğünde yeniden başlar ve bir QR kodu gösterir.
QR kodu, çökme ayrıntılarını içeren bir web sayfası açar, ancak geliştiricilere hiçbir veri gönderilmez. Yine de çökme raporunu bize e-postayla gönderebilirsiniz, memnun oluruz!
