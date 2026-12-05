[English](../README.md) · [Türkçe](../docs/README.tr.md) · **Nederlands (België)** · [Deutsch](../docs/README.de.md) · [Español](../docs/README.es.md) · [Português](../docs/README.pt.md) · [Français](../docs/README.fr.md)

![CamOnPhone](../CamOnPhone-GitHub-Banner.png)

# CamOnPhone · Nederlands (België)

<a id="nl-be"></a>

Gebruik je Android-telefoon als webcam, pc-microfoon of pc-luidspreker. Kies de CamOnPhone-apparaten die je nodig hebt in Windows of gebruik ze alle drie in Teams, Jitsi Meet en Google Meet.

Kies de voor- of achtercamera. Pauzeer video op je telefoon en toon een stilstaand beeld terwijl het gesprek doorgaat.

[**Download voor Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [**Download de Android-APK**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk) · [Updates](https://camonphone.com/nl-be/updates/)

<p>
  <a href="../assets/windows-nl-be.webp"><img src="../assets/windows-nl-be.webp" alt="CamOnPhone op Windows met CamOnPhone Microphone en CamOnPhone Speaker geselecteerd." width="560"></a>
  <a href="../assets/android-nl-be.webp"><img src="../assets/android-nl-be.webp" alt="Het CamOnPhone-scherm op Android met QR-koppeling en geluidsinstellingen." width="230"></a>
</p>

- **Geluid in twee richtingen** · Gebruik de telefoonmicrofoon om te spreken. Kies ook tijdens het gesprek tussen de oorluidspreker en de luidspreker.
- **Camera vooraan en achteraan** · Kies de voor- of achtercamera. Zodra je beeld ziet, start de webcam automatisch.
- **Koppelen met een QR-code** · Scan de Windows-code één keer per sessie. CamOnPhone gebruikt Wi-Fi Direct en probeert na een korte onderbreking automatisch opnieuw te verbinden.

## Installatie

1. **Windows instellen** · Open het installatieprogramma voor Windows, klik op Installeer CamOnPhone en geef toestemming als beheerder. CamOnPhone opent zodra de installatie klaar is. Daarna open je de app via het startmenu.
2. **Android instellen** · Open de Android-APK en volg de installatiestappen. Sta de camera en toegang tot nabije wifi-apparaten toe om te koppelen. Geef toegang tot de microfoon om je stem te delen.
3. **Koppelen met een QR-code** · Open het koppelscherm op Windows en scan de QR-code met CamOnPhone op Android. Bevestig de verbinding op je telefoon.
4. **Controleer het beeld in Windows** · Zodra het beeld op de pc verschijnt, kun je CamOnPhone als camera kiezen in je vergaderapp.
5. **Kies de apparaten voor je vergadering** · Open de audio- en video-instellingen van je vergaderapp en kies deze apparaten.

- **Camera** · CamOnPhone
- **Microfoon** · CamOnPhone Microphone
- **Luidspreker** · CamOnPhone Speaker

[**Stel je vergaderapp in · Microsoft Teams, Jitsi Meet, Google Meet**](#meetings)

<img src="../assets/windows-setup-nl-be.webp" width="346" height="125" alt="Het installatievenster met de knop Installeer CamOnPhone.">

<a id="meetings"></a>
## CamOnPhone gebruiken voor vergaderingen

Koppel je telefoon en wacht tot het beeld verschijnt in CamOnPhone op Windows. Zoek hieronder je vergaderapp en kies de hierboven vermelde camera, microfoon en luidspreker van CamOnPhone.

### Microsoft Teams

Open in Teams voor Windows Instellingen en meer → Instellingen → Apparaten. Kies de camera, microfoon en luidspreker. Kies Computeraudio wanneer je deelneemt.

### Jitsi Meet

Open de vergadering in je Windows-browser. Kies in de instellingen van Jitsi Meet de camera bij Video en de microfoon en luidspreker bij Audio.

### Google Meet

Open Meet in je Windows-browser. Ga vóór of tijdens de vergadering naar Meer opties → Instellingen. Kies de camera bij Video en de microfoon en luidspreker bij Audio.

Geef de browser toegang tot camera en microfoon. Kun je geen luidspreker kiezen in de vergadering? Stel dan CamOnPhone Speaker in als uitvoer voor je browser via Windows-instellingen → Systeem → Geluid → Volumemixer.

<a id="audio-demo"></a>
## Tweerichtingsaudio

Schakel in CamOnPhone op Android het delen van de telefoonmicrofoon en het afspelen van pc-audio in. Kies de luidsprekermodus om de vergadering via je telefoon te horen.

![Animatie. Je telefoonmicrofoon stuurt je stem naar de vergadering, en het geluid van de andere deelnemers speelt af op je telefoon.](../assets/meeting-audio-nl-be.gif)

Vraag iemand in de vergadering of die je hoort. Laat die persoon daarna spreken en controleer of je de reactie via je telefoon hoort.

### Gebruik je telefoon als microfoon voor Windows

Gebruik je Android-telefoon als microfoon voor gesprekken of opnames. Koppel hem aan je pc, zet het delen van de telefoonmicrofoon aan en kies CamOnPhone Microphone als invoer in je Windows-app.

### Gebruik je telefoon als luidspreker voor je pc

Speel Windows-geluid af via de luidspreker van je Android-telefoon. Schakel pc-audio in CamOnPhone op Android in en kies Luidspreker. Kies daarna CamOnPhone Speaker als uitvoer in Windows of in de app die het geluid afspeelt.

## Windows-stuurprogramma’s

De installer registreert de virtuele camera. CamOnPhone schakelt die in zodra het eerste beeld van je telefoon binnenkomt.

CamOnPhone Microphone verstuurt je stem. CamOnPhone Speaker stuurt het gespreksgeluid naar je telefoon. De installer bevat het ondertekende USB/IP-onderdeel waarmee Windows deze apparaten koppelt. De eerste installatie voegt de camera- en audio-onderdelen toe voor alle Windows-gebruikers.

## Wat zit er in het Windows-installatieprogramma?

Het x64-installatieprogramma voor 0.0.2 Public Alpha bevat de .NET-runtime en de camera- en geluidscomponenten voor offline installatie. De tabel toont de geschatte downloadgrootte per onderdeel.

| Onderdeel | Downloadgrootte |
| --- | ---: |
| .NET 10-runtime, WinForms, Windows-API-bibliotheken en opstartprogramma | 55,46 MB |
| Ondertekend USB/IP-installatieprogramma voor geluid in twee richtingen | 26,08 MB |
| CamOnPhone-hulpprogramma voor geluid | 0,44 MB |
| DLL voor de virtuele camera | 0,16 MB |
| CamOnPhone-app, afbeeldingen en overige bestanden | 1,58 MB |
| **Totaal** | 83,73 MB |

[CamOnPhone · Open de installatiegids](https://camonphone.com/nl-be/#kurulum)
