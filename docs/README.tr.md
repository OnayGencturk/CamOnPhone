[English](../README.md) · **Türkçe** · [Nederlands (België)](../docs/README.nl-be.md) · [Deutsch](../docs/README.de.md) · [Español](../docs/README.es.md) · [Português](../docs/README.pt.md) · [Français](../docs/README.fr.md)

![CamOnPhone](../CamOnPhone-GitHub-Banner.png)

# CamOnPhone · Türkçe

<a id="tr"></a>

Android telefonunu Windows’ta web kamera, PC mikrofonu veya PC hoparlörü olarak kullan. İhtiyacın olan CamOnPhone aygıtlarını seç veya üçünü Teams, Jitsi Meet ve Google Meet’te birlikte kullan.

Ön veya arka kamerayı seç. Görüşme sürerken telefondan görüntüyü durdurup sabit bir görsel gösterebilirsin.

[**Windows için indir**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [**Android APK’yı indir**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk) · [Güncellemeler](https://camonphone.com/tr/updates/)

<p>
  <a href="../assets/windows-tr.webp"><img src="../assets/windows-tr.webp" alt="Windows’ta CamOnPhone Microphone ve CamOnPhone Speaker seçili." width="560"></a>
  <a href="../assets/android-tr.webp"><img src="../assets/android-tr.webp" alt="CamOnPhone Android ekranında QR eşleştirme ve ses seçenekleri." width="230"></a>
</p>

- **İki yönlü ses** · Sesini telefon mikrofonundan gönder. Gelen ses için bağlantı sırasında ahize veya hoparlörü seç.
- **Ön ve arka kamera** · Ön veya arka kamerayı seç. Telefon görüntüsü geldiğinde web kamera otomatik açılır.
- **QR kodla eşleştirme** · Oturum başında Windows kodunu bir kez okut. CamOnPhone Wi-Fi Direct ile bağlanır ve kısa kesintilerden sonra otomatik olarak yeniden bağlanmayı dener.

## Kurulum

1. **Windows’u hazırla** · Windows kurucusunu aç, CamOnPhone’u kur düğmesine bas ve Windows’un yönetici onayını ver. Kurulum bitince CamOnPhone otomatik açılır. Sonraki açılışlarda Başlat menüsünden CamOnPhone’u seç.
2. **Android’i hazırla** · Android APK’sını aç ve kurulum adımlarını izle. Eşleştirme için kamera ve yakındaki Wi-Fi erişimine izin ver. Sesini göndermek için mikrofon erişimini aç.
3. **QR kodla eşleştirme** · Windows’ta eşleştirme ekranını aç ve QR kodunu Android’de CamOnPhone ile okut. Telefonda bağlantıyı onayla.
4. **Windows’ta görüntüyü kontrol et** · Görüntü PC’de belirdiğinde görüşme uygulamasından CamOnPhone kamerasını seçebilirsin.
5. **Görüşme aygıtlarını seç** · Görüşme uygulamanda ses ve görüntü ayarlarını aç, ardından bu aygıtları seç.

- **Kamera** · CamOnPhone
- **Mikrofon** · CamOnPhone Microphone
- **Hoparlör** · CamOnPhone Speaker

[**Görüşme uygulamana göre ayarla · Microsoft Teams, Jitsi Meet, Google Meet**](#meetings)

<img src="../assets/windows-setup-tr.webp" width="346" height="125" alt="CamOnPhone’u kur düğmesinin yer aldığı Windows kurulum penceresi.">

<a id="meetings"></a>
## CamOnPhone’u görüşmelerde kullan

Telefonu eşleştir ve görüntünün Windows’ta CamOnPhone’a gelmesini bekle. Aşağıdan görüşme uygulamanı bul ve yukarıdaki CamOnPhone kamera, mikrofon ve hoparlör aygıtlarını seç.

### Microsoft Teams

Windows’ta Teams’i aç. Ayarlar ve daha fazlası → Ayarlar → Cihazlar bölümünden kamera, mikrofon ve hoparlörü seç. Toplantıya katılırken Bilgisayar sesi’ni seç.

### Jitsi Meet

Toplantıyı Windows’ta tarayıcıdan aç. Jitsi Meet ayarlarında Video bölümünden kamerayı, Ses bölümünden mikrofonu ve hoparlörü seç.

### Google Meet

Windows’ta Meet’i tarayıcıdan aç. Toplantıdan önce veya toplantı sırasında Diğer seçenekler → Ayarlar’a git. Kamerayı Video, mikrofonu ve hoparlörü Ses bölümünden seç.

Tarayıcı istediğinde kamera ve mikrofon erişimine izin ver. Görüşmede hoparlör seçeneği yoksa Windows’ta Ayarlar → Sistem → Ses → Ses düzeyi karıştırıcısı bölümünden tarayıcının çıkışını CamOnPhone Speaker olarak ayarla.

<a id="audio-demo"></a>
## İki yönlü ses

Android’de CamOnPhone’un telefon mikrofonunu gönderme ve PC sesini oynatma seçeneklerini aç. Görüşmeyi telefonun hoparlöründen duymak için hoparlör modunu seç.

![Animasyonlu demo. Telefonun mikrofonu sesini görüşmeye gönderir, diğer katılımcıların sesi telefonundan çalar.](../assets/meeting-audio-tr.gif)

Görüşmedeki birinden seni duyduğunu doğrulamasını iste. Sonra o konuşurken sesinin telefondan geldiğini kontrol et.

### Telefonunu Windows için mikrofon olarak kullan

Android telefonunu görüşme veya ses kaydı için mikrofon olarak kullan. Telefonu PC ile eşleştir, mikrofon paylaşımını aç ve Windows uygulamasında giriş olarak CamOnPhone Microphone’u seç.

### Telefonunu PC hoparlörü olarak kullan

Windows sesini Android telefonunun hoparlöründen dinle. Android’de CamOnPhone’da PC sesini oynatmayı aç ve Hoparlör’ü seç. Ardından Windows’ta veya sesi çalan uygulamada çıkış aygıtı olarak CamOnPhone Speaker’ı seç.

## Windows sürücüleri

Kurucu sanal kamerayı Windows’a kaydeder. Telefondan ilk görüntü gelince CamOnPhone kamerayı otomatik açar.

CamOnPhone Microphone sesini görüşmeye gönderir. CamOnPhone Speaker gelen sesi telefona iletir. Kurucu, Windows’un bu aygıtları bağlamak için kullandığı imzalı USB/IP bileşenini içerir. Windows’ta ilk kurulum kamera ve ses bileşenlerini tüm kullanıcılar için ekler.

## Windows kurucusunun içeriği

0.0.2 Public Alpha x64 kurucusu, çevrimdışı kurulum için .NET çalışma zamanını ve kamera ile ses bileşenlerini içerir. Aşağıdaki değerler indirilen dosyanın yaklaşık boyutlarıdır.

| Bileşen | İndirme boyutu |
| --- | ---: |
| .NET 10 çalışma zamanı, WinForms, Windows API kitaplıkları ve başlatıcı | 55,46 MB |
| İki yönlü ses için imzalı USB/IP kurucusu | 26,08 MB |
| CamOnPhone ses yardımcı programı | 0,44 MB |
| Sanal kamera DLL’i | 0,16 MB |
| CamOnPhone uygulaması, görseller ve diğer dosyalar | 1,58 MB |
| **Toplam** | 83,73 MB |

[CamOnPhone · Kurulum rehberini aç](https://camonphone.com/tr/#kurulum)
