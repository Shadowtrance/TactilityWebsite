---
title: "Kullanım Alanları"
description: "Tactility ne için kullanılıyor: profesyoneller için saha araçları, ESP32'de 3D oyunlar ve üretmeyi, denemeyi seven maker'lar için bir platform."
toc: true
---

Tactility, uygun fiyatlı bir ESP32 cihazını, yapacağınız işe göre şekillendirebileceğiniz bir cep bilgisayarına dönüştürür.
İşte kullanım alanlarından bazıları.

## Profesyoneller {#professionals}

Teknisyenler, elektrikçiler, tesisatçılar ve güvenlik uzmanları için Tactility cihazı, dizüstü bilgisayarın pratik olmadığı yerlere götürülebilen cep boyutunda bir alet çantasıdır.

- **Saha araçları**: Ekipmanları sahada inceleyin ve yapılandırın. Örneğin **Serial Console** uygulaması cihazlarla UART üzerinden iletişim kurar, **GPIO** uygulaması ise her pinin anlık durumunu gösterir.
- **Ölçümler ve sensörler**: Sensörleri ve modülleri I2C, SPI ve UART üzerinden okuyun; desteklenen cihazlarda GPS, ses ve daha fazlasını da kullanın.
- **Kablosuz**: Şebeke kapsamasının olmadığı yerlerde bile Wi-Fi, Bluetooth LE, ESP-NOW ve LoRa mesh ağlarıyla çalışın.
- **Genişletilebilir**: Donanım yazılımını yeniden yüklemeden, çalışma sırasında yeni çevre birimleri ve sürücüler ekleyin.
- **Özel araçlar**: Kendi uygulamalarınızı ve betiklerinizi SD karttan çalıştırın ve cihazı doğrudan ihtiyacınız olan araçla açın.
- **Modern geliştirme araçları**: Cihazları tarayıcıdan uzaktan yönetin, uygulamaları Wi-Fi üzerinden geliştirip dağıtın ve simülatörle bilgisayarınızda test edin.

## Oyun {#gaming}

ESP32 cihazları göründüklerinden daha yeteneklidir. Tactility, ekran sürücüsüne hızlı erişimle oyunlara ekran ve giriş üzerinde tam denetim sağlar.

- **Oyunlar**: [Jet](https://github.com/cubecoders/jet) motoruyla 3D oyunlar oynayın veya Deki ile geliştirilmiş oyunları çalıştırın.
- **Akıcı performans**: Arka planda Wi-Fi bağlantısı sürerken DOOM akıcı çalışır. Mesh mesajları gelmeye devam eder ve oyununuz bittiğinde okunmaya hazırdır.
- **İstediğiniz gibi oynayın**: Dokunmatik ekran, klavye, iztopu veya düğmeler kullanın.

## Maker'lar {#makers}

Donanımla denemeler yapmayı, kendi cihazlarını üretmeyi veya bir fikri projeye dönüştürmeyi sevenler için.

- **Elinizdeki donanımla başlayın**: Tactility, klavyeli el cihazlarından tabletlere ve büyük dokunmatik panellere kadar [birçok cihazda](tr/supported-devices.md) çalışır.
- **Kendi cihazınızı yapın**: Cihazlar, aygıt ağaçlarıyla (device tree) tanımlanır. Kendi donanımınız için destek eklemek, büyük ölçüde onu tanımlamaktan ve eksik sürücüleri eklemekten ibarettir.
- **Donanım yazılımını yeniden derlemeden uygulama yazın**: Uygulamaları SD karta koyun veya bilgisayarınızdan Wi-Fi üzerinden yükleyin. Kullanıcı arayüzleri için [LVGL](https://lvgl.io) kullanın ya da pikselleri doğrudan ekrana çizin.
- **Bilgisayarınızda deneyin**: Simülatör, farklı ekran boyutları için profillerle Linux, macOS ve Windows'ta (WSL ile) çalışır.
- **Doğrudan cihazda kod yazın**: Terminal'deki **xcc700** ve **rcc700** derleyicileriyle küçük C programlarını doğrudan cihazda derleyin.
- **Her şeyi bağlayın**: I2C, SPI ve UART'ı kullanmak daha kolay ve güvenlidir; sürücüler ekran, dokunmatik, klavye, GPS, ses ve güç için ortak arayüzler kullanır.
- **Uygulamaların ötesine geçin**: Uygulama paketleri, açılıştan sonra kullanılabilen sürücü modülleri ve arka plan hizmetleri içerebilir.
- **Müzik yapın**: Cihazınızı herhangi bir DAW veya synthesizer için MIDI denetleyicisine dönüştürün ya da doğrudan cihazda chiptune besteleyin.
- **Bir işletim sisteminin nasıl çalıştığını öğrenin**: Tactility; keşfedebileceğiniz çekirdeği, sürücü modeli ve hizmetleriyle açık kaynaklıdır.

Başlamak için [geliştirici belgelerine](https://docs.tactilityproject.org) (İngilizce) bakın veya üzerinde çalıştığınız projeyi [toplulukla](tr/community.md) paylaşın.
