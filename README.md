![CamOnPhone](CamOnPhone-GitHub-Banner.png)

# CamOnPhone

**Use your phone as a camera for Windows 11.** CamOnPhone pairs your Android phone over Wi-Fi Direct so you can use it as a wireless webcam with two-way audio in Microsoft Teams, Jitsi Meet, and Google Meet. Choose the front or rear camera, speak into the phone microphone, and hear the meeting through the phone speaker.

**0.0.1 Public Alpha** · [Windows 11 x64](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [Android 10+](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk) · [Release notes](https://github.com/OnayGencturk/CamOnPhone/releases/tag/v0.0.1-alpha)

[English](#en) · [Türkçe](#tr) · [Nederlands (België)](#nl-be) · [Deutsch](#de) · [Español](#es) · [Português](#pt) · [Français](#fr)

## Quick start

1. Install CamOnPhone on your Windows PC and Android phone using both downloads above.
2. Select **Connect phone** on the PC. In CamOnPhone on Android, tap **Scan PC QR code** and scan the code on the Windows screen.
3. When the phone preview appears, select **CamOnPhone** as the camera, **CamOnPhone Microphone** as the microphone, and **CamOnPhone Speaker** as the speaker in your meeting app.

[Setup for Microsoft Teams, Jitsi Meet, and Google Meet](Meeting-Setup.md) · [Watch the two-way audio demo](Meeting-Setup.md#two-way-audio)

<a id="en"></a>
## English

Use your smartphone as a camera for video calls. Install CamOnPhone on your Windows PC and Android phone, scan the pairing QR code, then select the CamOnPhone camera, microphone, and speaker in your meeting app.

[**Download for Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [**Download the Android APK**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk)

<p>
  <a href="assets/windows-en.webp"><img src="assets/windows-en.webp" alt="CamOnPhone for Windows with CamOnPhone Microphone and CamOnPhone Speaker selected." width="560"></a>
  <a href="assets/android-en.webp"><img src="assets/android-en.webp" alt="The CamOnPhone Android screen with QR pairing and audio controls." width="170"></a>
</p>

- **Two-way audio** · Send your voice through the phone microphone. Choose the earpiece or loudspeaker for incoming audio, even while connected.
- **Front and rear camera** · Choose the front or rear lens. The webcam starts automatically when the phone picture appears.
- **QR pairing** · Scan the Windows code once per session. CamOnPhone connects over Wi-Fi Direct and retries automatically after a brief interruption.

### Set-up

1. **Set up Windows** · Open the Windows installer, click Install CamOnPhone and approve the administrator prompt. CamOnPhone opens when installation is complete. After that, open it from the Start menu.
2. **Set up Android** · Open the Android APK and follow the installation prompts. Allow camera and nearby Wi-Fi access for pairing. Enable microphone access to send your voice.
3. **QR pairing** · Open the pairing screen on Windows and scan its QR code from CamOnPhone on Android. Confirm the connection on your phone.
4. **Check the picture on Windows** · Once the picture appears on the PC, the virtual webcam is ready to select in your meeting app.
5. **Choose devices for your meeting** · Open the audio and video settings in your meeting app and select these devices.

- **Camera** · CamOnPhone
- **Microphone** · CamOnPhone Microphone
- **Speaker** · CamOnPhone Speaker

[**Find your meeting app · Microsoft Teams, Jitsi Meet, Google Meet**](Meeting-Setup.md#en)

<img src="assets/windows-setup-en.webp" width="346" height="125" alt="The CamOnPhone installer window with the Install CamOnPhone button.">

### Windows drivers

The installer registers the virtual camera. CamOnPhone enables it after the first image arrives from your phone.

CamOnPhone Microphone carries your voice to the call. CamOnPhone Speaker sends the call audio to your phone. The installer includes the signed USB/IP component Windows uses to connect these devices. The first Windows installation adds the camera and audio components for all users.

### What's in the Windows installer

The x64 installer for 0.0.1 Public Alpha includes the .NET runtime and the camera and audio components for offline installation. Sizes below are approximate and refer to the download.

| Component | Download size |
| --- | ---: |
| .NET 10 runtime, WinForms, Windows API libraries and launcher | 55.46 MB |
| Signed USB/IP installer for two-way audio | 26.08 MB |
| CamOnPhone audio helper | 0.44 MB |
| Virtual camera DLL | 0.16 MB |
| CamOnPhone app, images and other files | 1.58 MB |
| **Total** | 83.73 MB |

[CamOnPhone · Open the set-up guide](https://camonphone.com/#kurulum)

---

<a id="tr"></a>
## Türkçe

Android telefonunu Windows 11 için kablosuz web kamerasına dönüştür. Microsoft Teams, Jitsi Meet veya Google Meet’te telefonunu kamera ve mikrofon olarak kullan, görüşme sesini telefon hoparlöründen dinle.

[**Windows için indir**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [**Android APK’yı indir**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk)

<p>
  <a href="assets/windows-tr.webp"><img src="assets/windows-tr.webp" alt="Windows’ta CamOnPhone Microphone ve CamOnPhone Speaker seçili." width="560"></a>
  <a href="assets/android-tr.webp"><img src="assets/android-tr.webp" alt="CamOnPhone Android ekranında QR eşleştirme ve ses seçenekleri." width="170"></a>
</p>

- **İki yönlü ses** · Sesini telefon mikrofonundan gönder. Gelen ses için bağlantı sırasında ahize veya hoparlörü seç.
- **Ön ve arka kamera** · Ön veya arka kamerayı seç. Telefon görüntüsü geldiğinde web kamera otomatik açılır.
- **QR kodla eşleştirme** · Oturum başında Windows kodunu bir kez okut. CamOnPhone Wi-Fi Direct ile bağlanır ve kısa kesintilerden sonra otomatik olarak yeniden bağlanmayı dener.

### Kurulum

1. **Windows’u hazırla** · Windows kurucusunu aç, CamOnPhone’u kur düğmesine bas ve Windows’un yönetici onayını ver. Kurulum bitince CamOnPhone otomatik açılır. Sonraki açılışlarda Başlat menüsünden CamOnPhone’u seç.
2. **Android’i hazırla** · Android APK’sını aç ve kurulum adımlarını izle. Eşleştirme için kamera ve yakındaki Wi-Fi erişimine izin ver. Sesini göndermek için mikrofon erişimini aç.
3. **QR kodla eşleştirme** · Windows’ta eşleştirme ekranını aç ve QR kodunu Android’de CamOnPhone ile okut. Telefonda bağlantıyı onayla.
4. **Windows’ta görüntüyü kontrol et** · Görüntü PC’de belirdiğinde görüşme uygulamasından CamOnPhone kamerasını seçebilirsin.
5. **Görüşme aygıtlarını seç** · Görüşme uygulamanda ses ve görüntü ayarlarını aç, ardından bu aygıtları seç.

- **Kamera** · CamOnPhone
- **Mikrofon** · CamOnPhone Microphone
- **Hoparlör** · CamOnPhone Speaker

[**Görüşme uygulamana göre ayarla · Microsoft Teams, Jitsi Meet, Google Meet**](Meeting-Setup.md#tr)

<img src="assets/windows-setup-tr.webp" width="346" height="125" alt="CamOnPhone’u kur düğmesinin yer aldığı Windows kurulum penceresi.">

### Windows sürücüleri

Kurucu sanal kamerayı Windows’a kaydeder. Telefondan ilk görüntü gelince CamOnPhone kamerayı otomatik açar.

CamOnPhone Microphone sesini görüşmeye gönderir. CamOnPhone Speaker gelen sesi telefona iletir. Kurucu, Windows’un bu aygıtları bağlamak için kullandığı imzalı USB/IP bileşenini içerir. Windows’ta ilk kurulum kamera ve ses bileşenlerini tüm kullanıcılar için ekler.

### Windows kurucusunun içeriği

0.0.1 Public Alpha x64 kurucusu, çevrimdışı kurulum için .NET çalışma zamanını ve kamera ile ses bileşenlerini içerir. Aşağıdaki değerler indirilen dosyanın yaklaşık boyutlarıdır.

| Bileşen | İndirme boyutu |
| --- | ---: |
| .NET 10 çalışma zamanı, WinForms, Windows API kitaplıkları ve başlatıcı | 55,46 MB |
| İki yönlü ses için imzalı USB/IP kurucusu | 26,08 MB |
| CamOnPhone ses yardımcı programı | 0,44 MB |
| Sanal kamera DLL’i | 0,16 MB |
| CamOnPhone uygulaması, görseller ve diğer dosyalar | 1,58 MB |
| **Toplam** | 83,73 MB |

[CamOnPhone · Kurulum rehberini aç](https://camonphone.com/tr/#kurulum)

---

<a id="nl-be"></a>
## Nederlands (België)

Maak van je Android-telefoon een draadloze webcam voor Windows 11. Gebruik de telefoon als camera en microfoon in Microsoft Teams, Jitsi Meet of Google Meet en beluister de vergadering via de telefoonluidspreker.

[**Download voor Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [**Download de Android-APK**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk)

<p>
  <a href="assets/windows-nl-be.webp"><img src="assets/windows-nl-be.webp" alt="CamOnPhone op Windows met CamOnPhone Microphone en CamOnPhone Speaker geselecteerd." width="560"></a>
  <a href="assets/android-nl-be.webp"><img src="assets/android-nl-be.webp" alt="Het CamOnPhone-scherm op Android met QR-koppeling en geluidsinstellingen." width="170"></a>
</p>

- **Geluid in twee richtingen** · Gebruik de telefoonmicrofoon om te spreken. Kies ook tijdens het gesprek tussen de oorluidspreker en de luidspreker.
- **Camera vooraan en achteraan** · Kies de voor- of achtercamera. Zodra je beeld ziet, start de webcam automatisch.
- **Koppelen met een QR-code** · Scan de Windows-code één keer per sessie. CamOnPhone gebruikt Wi-Fi Direct en probeert na een korte onderbreking automatisch opnieuw te verbinden.

### Installatie

1. **Windows instellen** · Open het installatieprogramma voor Windows, klik op Installeer CamOnPhone en geef toestemming als beheerder. CamOnPhone opent zodra de installatie klaar is. Daarna open je de app via het startmenu.
2. **Android instellen** · Open de Android-APK en volg de installatiestappen. Sta de camera en toegang tot nabije wifi-apparaten toe om te koppelen. Geef toegang tot de microfoon om je stem te delen.
3. **Koppelen met een QR-code** · Open het koppelscherm op Windows en scan de QR-code met CamOnPhone op Android. Bevestig de verbinding op je telefoon.
4. **Controleer het beeld in Windows** · Zodra het beeld op de pc verschijnt, kun je CamOnPhone als camera kiezen in je vergaderapp.
5. **Kies de apparaten voor je vergadering** · Open de audio- en video-instellingen van je vergaderapp en kies deze apparaten.

- **Camera** · CamOnPhone
- **Microfoon** · CamOnPhone Microphone
- **Luidspreker** · CamOnPhone Speaker

[**Stel je vergaderapp in · Microsoft Teams, Jitsi Meet, Google Meet**](Meeting-Setup.md#nl-be)

<img src="assets/windows-setup-nl-be.webp" width="346" height="125" alt="Het installatievenster met de knop Installeer CamOnPhone.">

### Windows-stuurprogramma’s

De installer registreert de virtuele camera. CamOnPhone schakelt die in zodra het eerste beeld van je telefoon binnenkomt.

CamOnPhone Microphone verstuurt je stem. CamOnPhone Speaker stuurt het gespreksgeluid naar je telefoon. De installer bevat het ondertekende USB/IP-onderdeel waarmee Windows deze apparaten koppelt. De eerste installatie voegt de camera- en audio-onderdelen toe voor alle Windows-gebruikers.

### Wat zit er in het Windows-installatieprogramma?

Het x64-installatieprogramma voor 0.0.1 Public Alpha bevat de .NET-runtime en de camera- en geluidscomponenten voor offline installatie. De tabel toont de geschatte downloadgrootte per onderdeel.

| Onderdeel | Downloadgrootte |
| --- | ---: |
| .NET 10-runtime, WinForms, Windows-API-bibliotheken en opstartprogramma | 55,46 MB |
| Ondertekend USB/IP-installatieprogramma voor geluid in twee richtingen | 26,08 MB |
| CamOnPhone-hulpprogramma voor geluid | 0,44 MB |
| DLL voor de virtuele camera | 0,16 MB |
| CamOnPhone-app, afbeeldingen en overige bestanden | 1,58 MB |
| **Totaal** | 83,73 MB |

[CamOnPhone · Open de installatiegids](https://camonphone.com/nl-be/#kurulum)

---

<a id="de"></a>
## Deutsch

Mach dein Android-Smartphone zur drahtlosen Webcam für Windows 11. Nutze es in Microsoft Teams, Jitsi Meet oder Google Meet als Kamera und Mikrofon und höre den Gesprächston über den Telefonlautsprecher.

[**Für Windows herunterladen**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [**Android-APK herunterladen**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk)

<p>
  <a href="assets/windows-de.webp"><img src="assets/windows-de.webp" alt="CamOnPhone für Windows mit ausgewähltem CamOnPhone Microphone und CamOnPhone Speaker." width="560"></a>
  <a href="assets/android-de.webp"><img src="assets/android-de.webp" alt="Die CamOnPhone-Ansicht auf Android mit QR-Kopplung und Audiooptionen." width="170"></a>
</p>

- **Audio in beide Richtungen** · Sprich über das Telefonmikrofon. Für den eingehenden Ton kannst du während der Verbindung zwischen Hörer und Lautsprecher wechseln.
- **Front- und Rückkamera** · Wähle die Vorder- oder Rückkamera. Sobald das Bild am PC erscheint, startet die Webcam automatisch.
- **Kopplung per QR-Code** · Scanne den Windows-Code einmal pro Sitzung. CamOnPhone verbindet sich über Wi-Fi Direct und versucht es nach einer kurzen Unterbrechung automatisch erneut.

### Einrichtung

1. **Windows einrichten** · Öffne das Installationsprogramm für Windows, klicke auf CamOnPhone installieren und bestätige die Administratorabfrage. Nach der Installation öffnet sich CamOnPhone automatisch. Danach findest du die App im Startmenü.
2. **Android einrichten** · Öffne die Android-APK und folge den Installationshinweisen. Erlaube für die Kopplung Kamera und WLAN-Geräte in der Nähe. Erlaube den Mikrofonzugriff, um deine Stimme zu übertragen.
3. **Kopplung per QR-Code** · Öffne die Kopplungsansicht in Windows und scanne den QR-Code mit CamOnPhone auf Android. Bestätige die Verbindung auf dem Smartphone.
4. **Bild unter Windows prüfen** · Sobald das Bild am PC erscheint, kannst du CamOnPhone in deiner Meeting-App als Kamera wählen.
5. **Geräte für die Besprechung wählen** · Öffne die Audio- und Videoeinstellungen deiner Meeting-App und wähle diese Geräte.

- **Kamera** · CamOnPhone
- **Mikrofon** · CamOnPhone Microphone
- **Lautsprecher** · CamOnPhone Speaker

[**Meeting-App einrichten · Microsoft Teams, Jitsi Meet, Google Meet**](Meeting-Setup.md#de)

<img src="assets/windows-setup-de.webp" width="346" height="125" alt="Das Installationsfenster mit der Schaltfläche CamOnPhone installieren.">

### Windows-Treiber

Das Installationsprogramm registriert die virtuelle Kamera. CamOnPhone aktiviert sie, sobald das erste Bild vom Telefon eintrifft.

CamOnPhone Microphone überträgt deine Stimme ins Meeting. CamOnPhone Speaker leitet den Ton ans Telefon. Das Installationsprogramm enthält die signierte USB/IP-Komponente, mit der Windows diese Geräte verbindet. Bei der ersten Windows-Installation werden Kamera und Audio für alle Benutzer eingerichtet.

### Inhalt des Windows-Installationspakets

Das x64-Installationspaket für 0.0.1 Public Alpha enthält die .NET-Laufzeitumgebung sowie die Kamera- und Audiokomponenten für eine Offlineinstallation. Die Tabelle zeigt die ungefähren Größen im Download.

| Komponente | Downloadgröße |
| --- | ---: |
| .NET-10-Laufzeitumgebung, WinForms, Windows-API-Bibliotheken und Startprogramm | 55,46 MB |
| Signiertes USB/IP-Installationsprogramm für Audio in beide Richtungen | 26,08 MB |
| CamOnPhone-Audiohilfsprogramm | 0,44 MB |
| DLL für die virtuelle Kamera | 0,16 MB |
| CamOnPhone-Anwendung, Bilder und weitere Dateien | 1,58 MB |
| **Gesamt** | 83,73 MB |

[CamOnPhone · Einrichtungsanleitung öffnen](https://camonphone.com/de/#kurulum)

---

<a id="es"></a>
## Español

Convierte tu teléfono Android en una webcam inalámbrica para Windows 11. Úsalo como cámara y micrófono en Microsoft Teams, Jitsi Meet o Google Meet y escucha la reunión por el altavoz del teléfono.

[**Descargar para Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [**Descargar el APK de Android**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk)

<p>
  <a href="assets/windows-es.webp"><img src="assets/windows-es.webp" alt="CamOnPhone para Windows con CamOnPhone Microphone y CamOnPhone Speaker seleccionados." width="560"></a>
  <a href="assets/android-es.webp"><img src="assets/android-es.webp" alt="Pantalla de CamOnPhone en Android con vinculación por QR y controles de audio." width="170"></a>
</p>

- **Audio bidireccional** · Habla por el micrófono del teléfono. Puedes cambiar entre el auricular y el altavoz durante la conexión.
- **Cámara frontal y trasera** · Elige la cámara frontal o trasera. La webcam se activa al aparecer la imagen del teléfono.
- **Vinculación con código QR** · Escanea el código de Windows una vez por sesión. CamOnPhone se conecta por Wi-Fi Direct y vuelve a intentarlo automáticamente tras un corte breve.

### Configuración

1. **Configurar Windows** · Abre el instalador de Windows, haz clic en Instalar CamOnPhone y acepta el aviso de administrador. CamOnPhone se abre cuando termina la instalación. Después puedes abrirlo desde el menú Inicio.
2. **Configurar Android** · Abre el APK de Android y sigue los pasos. Permite el acceso a la cámara y a dispositivos Wi-Fi cercanos para vincular. Concede acceso al micrófono para enviar tu voz.
3. **Vinculación con código QR** · Abre la pantalla de vinculación en Windows y escanea el código QR desde CamOnPhone en Android. Confirma la conexión en el móvil.
4. **Comprueba la imagen en Windows** · Cuando aparezca la imagen en el PC, elige CamOnPhone como cámara en tu aplicación de reuniones.
5. **Elegir los dispositivos de la reunión** · Abre los ajustes de audio y vídeo de tu aplicación de reuniones y elige estos dispositivos.

- **Cámara** · CamOnPhone
- **Micrófono** · CamOnPhone Microphone
- **Altavoz** · CamOnPhone Speaker

[**Configura tu aplicación de reuniones · Microsoft Teams, Jitsi Meet, Google Meet**](Meeting-Setup.md#es)

<img src="assets/windows-setup-es.webp" width="346" height="125" alt="Ventana del instalador con el botón Instalar CamOnPhone.">

### Controladores de Windows

El instalador registra la cámara virtual. CamOnPhone la activa al recibir la primera imagen del teléfono.

CamOnPhone Microphone envía tu voz a la reunión. CamOnPhone Speaker envía el audio al teléfono. El instalador incluye el componente USB/IP firmado que Windows usa para conectar estos dispositivos. La primera instalación añade los componentes de cámara y audio para todos los usuarios de Windows.

### Contenido del instalador de Windows

El instalador x64 de 0.0.1 Public Alpha incluye el entorno de ejecución de .NET y los componentes de cámara y audio para la instalación sin conexión. La tabla indica los tamaños aproximados dentro de la descarga.

| Componente | Tamaño de descarga |
| --- | ---: |
| Entorno de ejecución de .NET 10, WinForms, bibliotecas de la API de Windows y lanzador | 55,46 MB |
| Instalador USB/IP firmado para audio bidireccional | 26,08 MB |
| Componente auxiliar de audio de CamOnPhone | 0,44 MB |
| DLL de la cámara virtual | 0,16 MB |
| Aplicación CamOnPhone, imágenes y otros archivos | 1,58 MB |
| **Total** | 83,73 MB |

[CamOnPhone · Abrir la guía de configuración](https://camonphone.com/es/#kurulum)

---

<a id="pt"></a>
## Português

Transforma o teu telemóvel Android numa webcam sem fios para Windows 11. Usa-o como câmara e microfone no Microsoft Teams, no Jitsi Meet ou no Google Meet e ouve a reunião pelo altifalante do telemóvel.

[**Descarregar para Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [**Descarregar o APK para Android**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk)

<p>
  <a href="assets/windows-pt.webp"><img src="assets/windows-pt.webp" alt="CamOnPhone para Windows com CamOnPhone Microphone e CamOnPhone Speaker selecionados." width="560"></a>
  <a href="assets/android-pt.webp"><img src="assets/android-pt.webp" alt="Ecrã do CamOnPhone no Android com emparelhamento por QR e controlos de áudio." width="170"></a>
</p>

- **Áudio bidirecional** · Usa o microfone do telemóvel. Podes alternar entre o auscultador e o altifalante durante a ligação.
- **Câmara frontal e traseira** · Escolhe a câmara frontal ou traseira. A webcam liga-se assim que aparece a imagem do telemóvel.
- **Emparelhamento por QR** · Lê o código do Windows uma vez por sessão. O CamOnPhone usa Wi-Fi Direct e tenta restabelecer a ligação após uma interrupção breve.

### Configuração

1. **Configurar o Windows** · Abre o instalador para Windows, clica em Instalar CamOnPhone e confirma a autorização de administrador. O CamOnPhone abre quando a instalação termina. Depois, podes abri-lo pelo menu Iniciar.
2. **Configurar o Android** · Abre o APK para Android e segue os passos. Permite o acesso à câmara e a dispositivos Wi-Fi próximos para emparelhar. Dá acesso ao microfone para enviares a tua voz.
3. **Emparelhamento por QR** · Abre o ecrã de emparelhamento no Windows e lê o código QR com o CamOnPhone no Android. Confirma a ligação no telemóvel.
4. **Confirma a imagem no Windows** · Quando aparecer a imagem no PC, escolhe CamOnPhone como câmara na aplicação de reuniões.
5. **Escolher os dispositivos da reunião** · Abre as definições de áudio e vídeo da tua aplicação de reuniões e escolhe estes dispositivos.

- **Câmara** · CamOnPhone
- **Microfone** · CamOnPhone Microphone
- **Altifalante** · CamOnPhone Speaker

[**Configura a tua aplicação de reuniões · Microsoft Teams, Jitsi Meet, Google Meet**](Meeting-Setup.md#pt)

<img src="assets/windows-setup-pt.webp" width="346" height="125" alt="Janela de instalação com o botão Instalar CamOnPhone.">

### Controladores do Windows

O instalador regista a câmara virtual. O CamOnPhone ativa-a assim que recebe a primeira imagem do telemóvel.

CamOnPhone Microphone envia a tua voz para a reunião. CamOnPhone Speaker envia o áudio para o telemóvel. O instalador inclui o componente USB/IP assinado que o Windows usa para ligar estes dispositivos. A primeira instalação adiciona os componentes de câmara e áudio para todos os utilizadores do Windows.

### Conteúdo do instalador do Windows

O instalador x64 da versão 0.0.1 Public Alpha inclui o ambiente de execução do .NET e os componentes de câmara e áudio para instalação offline. A tabela apresenta os tamanhos aproximados no ficheiro descarregado.

| Componente | Tamanho da transferência |
| --- | ---: |
| Ambiente de execução do .NET 10, WinForms, bibliotecas da API do Windows e iniciador | 55,46 MB |
| Instalador USB/IP assinado para áudio bidirecional | 26,08 MB |
| Componente auxiliar de áudio do CamOnPhone | 0,44 MB |
| DLL da câmara virtual | 0,16 MB |
| Aplicação CamOnPhone, imagens e outros ficheiros | 1,58 MB |
| **Total** | 83,73 MB |

[CamOnPhone · Abrir o guia de configuração](https://camonphone.com/pt/#kurulum)

---

<a id="fr"></a>
## Français

Transformez votre téléphone Android en webcam sans fil pour Windows 11. Utilisez-le comme caméra et micro dans Microsoft Teams, Jitsi Meet ou Google Meet et écoutez la réunion sur le haut-parleur du téléphone.

[**Télécharger pour Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Windows-0.0.1-alpha-x64.exe) · [**Télécharger l’APK Android**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.1-alpha/CamOnPhone-Android-0.0.1-alpha.apk)

<p>
  <a href="assets/windows-fr.webp"><img src="assets/windows-fr.webp" alt="CamOnPhone pour Windows avec CamOnPhone Microphone et CamOnPhone Speaker sélectionnés." width="560"></a>
  <a href="assets/android-fr.webp"><img src="assets/android-fr.webp" alt="L’écran de CamOnPhone sur Android avec l’association QR et les réglages audio." width="170"></a>
</p>

- **Audio bidirectionnel** · Parlez avec le micro du téléphone. Vous pouvez choisir l’écouteur ou le haut-parleur pendant la connexion.
- **Caméras avant et arrière** · Choisissez la caméra avant ou arrière. La webcam s’active dès que l’image du téléphone s’affiche.
- **Association par code QR** · Scannez le code Windows une fois par session. CamOnPhone utilise Wi-Fi Direct et tente de se reconnecter automatiquement après une courte coupure.

### Installation

1. **Configurer Windows** · Ouvre le programme d’installation de la version Windows, clique sur Installer CamOnPhone et accepte la demande d’autorisation administrateur. CamOnPhone s’ouvre à la fin de l’installation. Par la suite, ouvre-le depuis le menu Démarrer.
2. **Configurer Android** · Ouvre l’APK Android et suis les étapes. Autorise l’accès à la caméra et aux appareils Wi-Fi à proximité pour l’association. Autorise le micro pour transmettre ta voix.
3. **Association par code QR** · Ouvre l’écran d’association sur Windows et scanne son code QR avec CamOnPhone sur Android. Confirme la connexion sur le téléphone.
4. **Vérifier l’image sous Windows** · Dès que l’image apparaît sur le PC, choisissez CamOnPhone comme caméra dans votre application de réunion.
5. **Choisir les périphériques de réunion** · Ouvre les paramètres audio et vidéo de ton application de réunion et choisis ces périphériques.

- **Caméra** · CamOnPhone
- **Microphone** · CamOnPhone Microphone
- **Haut-parleur** · CamOnPhone Speaker

[**Configurer ton application de réunion · Microsoft Teams, Jitsi Meet, Google Meet**](Meeting-Setup.md#fr)

<img src="assets/windows-setup-fr.webp" width="346" height="125" alt="Fenêtre d’installation avec le bouton Installer CamOnPhone.">

### Pilotes Windows

Le programme d’installation enregistre la caméra virtuelle. CamOnPhone l’active dès réception de la première image du téléphone.

CamOnPhone Microphone transmet votre voix à la réunion. CamOnPhone Speaker envoie le son vers votre téléphone. Le programme d’installation inclut le composant USB/IP signé que Windows utilise pour connecter ces périphériques. La première installation ajoute les composants caméra et audio pour tous les utilisateurs de Windows.

### Contenu du programme d’installation Windows

Le programme d’installation x64 de la version 0.0.1 Public Alpha contient l’environnement d’exécution .NET et les composants de caméra et d’audio pour l’installation hors ligne. Le tableau indique leurs tailles approximatives dans le fichier téléchargé.

| Composant | Taille au téléchargement |
| --- | ---: |
| Environnement d’exécution .NET 10, WinForms, bibliothèques d’API Windows et lanceur | 55,46 MB |
| Programme d’installation USB/IP signé pour l’audio bidirectionnel | 26,08 MB |
| Utilitaire audio CamOnPhone | 0,44 MB |
| DLL de la caméra virtuelle | 0,16 MB |
| Application CamOnPhone, images et autres fichiers | 1,58 MB |
| **Total** | 83,73 MB |

[CamOnPhone · Ouvrir le guide d’installation](https://camonphone.com/fr/#kurulum)
