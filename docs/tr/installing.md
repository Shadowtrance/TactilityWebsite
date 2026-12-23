---
title: "Kurulum"
description: "Tactility'yi Web Yükleyici ile ESP32 cihazınıza yükleyin, bir sürümü elle yazın veya Linux ya da macOS yüklü bir bilgisayarda çalıştırın."
options:
  - title: Web Yükleyici
    text: Tactility'yi doğrudan tarayıcınızdan yükleyin. Ek araç gerekmez.
    label: Web Yükleyici'yi aç
    url: https://install.tactilityproject.org/?lang=tr
    primary: true
  - title: Sürümler
    text: Cihazınızın donanım yazılımını indirin ve aşağıda açıklandığı gibi kendiniz yükleyin.
    label: Bir sürüm indir
    url: https://github.com/ByteWelder/Tactility/releases
  - title: Masaüstü
    text: Tactility'yi Raspberry Pi veya başka bir 64 bit Linux bilgisayarda çalıştırın ya da Linux veya macOS'ta simülatörle deneyin.
    label: Masaüstü için indir
    url: https://docs.tactilityproject.org/main/user-guide/linux-desktop/
---

## Elle yükleme {#manual-flashing}

Bir sürüm indirdikten sonra [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html) aracının kurulu olduğundan emin olun.

Yükleme betiğini çalıştırın:

:::: tabs

::: tab Linux / macOS

Donanım yazılımını seri cihazınıza (genellikle `ttyACM0` veya `ttyUSB0`) yükleyin:

```bash
./flash.sh /dev/ttyACM0
```

Sorun giderme:

- 'function: not found' gibi bir hata alırsanız `bash` komutunuzun, fonksiyonları desteklemeyen başka bir kabuğa (örneğin dash) takma ad olarak tanımlanıp tanımlanmadığını kontrol edin. Öyleyse takma adı gerçek bash'i gösterecek şekilde değiştirin veya yukarıdaki komutu bash'in tam yoluyla çalıştırın (ör. `/usr/bin/bash ./flash /dev/ttyACM0`).
- 'No such file or directory [...] stub_flasher_32s3.json' gibi bir hata alırsanız esptool'u kaldırın ve pip/pip3 ile yeniden kurun. Bazı paket yöneticilerinde (apt gibi) S3 için [en güncel ikili dosyalar bulunmaz](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168).

:::

::: tab Windows

`COM` bağlantı noktasını belirterek yükleyin:

```powershell
flash.ps COM3
```

:::

::::

## Masaüstü ve simülatör {#desktop-and-simulator}

Tactility, ESP32 cihazı olmadan bilgisayarlarda da çalışır:

- [Linux Desktop](https://docs.tactilityproject.org/main/user-guide/linux-desktop/): Raspberry Pi (64 bit işletim sistemi) veya başka bir 64 bit Linux bilgisayarda; pencerede, tam ekranda ya da ekrandaki tek program olarak Tactility. Bilgisayarın Wi-Fi, Bluetooth, pil ve GPIO özelliklerini kullanır.
- [Simülatör](https://docs.tactilityproject.org/main/os-development/simulator/): Tactility'yi ve uygulamalarını, taklit edilen donanımla Linux veya macOS'ta deneyin.

İndirme bağlantıları bu sayfalardadır (İngilizce).

## Geliştirme derlemeleri {#development-builds}

GitHub'da oturum açtıysanız orada bazı derlemeleri bulabilirsiniz, ancak bunlar derlendikten sonra yalnızca birkaç gün veya hafta boyunca erişilebilir kalır:
- [Donanım yazılımı derlemeleri](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [SDK derlemeleri](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(ZIP dosyalarını bulmak için sayfanın en altına inin.)
