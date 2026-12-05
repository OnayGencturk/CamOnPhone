[English](../README.md) · [Türkçe](../docs/README.tr.md) · [Nederlands (België)](../docs/README.nl-be.md) · **Deutsch** · [Español](../docs/README.es.md) · [Português](../docs/README.pt.md) · [Français](../docs/README.fr.md)

![CamOnPhone](../CamOnPhone-GitHub-Banner.png)

# CamOnPhone · Deutsch

<a id="de"></a>

Nutze dein Android-Smartphone als Webcam, PC-Mikrofon oder PC-Lautsprecher. Wähle die CamOnPhone-Geräte, die du in Windows brauchst, oder nutze alle drei in Teams, Jitsi Meet und Google Meet.

Wähle die Vorder- oder Rückkamera. Pausiere das Video am Smartphone, um während des Gesprächs ein Standbild zu zeigen.

[**Für Windows herunterladen**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [**Android-APK herunterladen**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk) · [Updates](https://camonphone.com/de/updates/)

<p>
  <a href="../assets/windows-de.webp"><img src="../assets/windows-de.webp" alt="CamOnPhone für Windows mit ausgewähltem CamOnPhone Microphone und CamOnPhone Speaker." width="560"></a>
  <a href="../assets/android-de.webp"><img src="../assets/android-de.webp" alt="Die CamOnPhone-Ansicht auf Android mit QR-Kopplung und Audiooptionen." width="230"></a>
</p>

- **Audio in beide Richtungen** · Sprich über das Telefonmikrofon. Für den eingehenden Ton kannst du während der Verbindung zwischen Hörer und Lautsprecher wechseln.
- **Front- und Rückkamera** · Wähle die Vorder- oder Rückkamera. Sobald das Bild am PC erscheint, startet die Webcam automatisch.
- **Kopplung per QR-Code** · Scanne den Windows-Code einmal pro Sitzung. CamOnPhone verbindet sich über Wi-Fi Direct und versucht es nach einer kurzen Unterbrechung automatisch erneut.

## Einrichtung

1. **Windows einrichten** · Öffne das Installationsprogramm für Windows, klicke auf CamOnPhone installieren und bestätige die Administratorabfrage. Nach der Installation öffnet sich CamOnPhone automatisch. Danach findest du die App im Startmenü.
2. **Android einrichten** · Öffne die Android-APK und folge den Installationshinweisen. Erlaube für die Kopplung Kamera und WLAN-Geräte in der Nähe. Erlaube den Mikrofonzugriff, um deine Stimme zu übertragen.
3. **Kopplung per QR-Code** · Öffne die Kopplungsansicht in Windows und scanne den QR-Code mit CamOnPhone auf Android. Bestätige die Verbindung auf dem Smartphone.
4. **Bild unter Windows prüfen** · Sobald das Bild am PC erscheint, kannst du CamOnPhone in deiner Meeting-App als Kamera wählen.
5. **Geräte für die Besprechung wählen** · Öffne die Audio- und Videoeinstellungen deiner Meeting-App und wähle diese Geräte.

- **Kamera** · CamOnPhone
- **Mikrofon** · CamOnPhone Microphone
- **Lautsprecher** · CamOnPhone Speaker

[**Meeting-App einrichten · Microsoft Teams, Jitsi Meet, Google Meet**](#meetings)

<img src="../assets/windows-setup-de.webp" width="346" height="125" alt="Das Installationsfenster mit der Schaltfläche CamOnPhone installieren.">

<a id="meetings"></a>
## CamOnPhone in Meetings nutzen

Kopple dein Smartphone und warte, bis das Bild in CamOnPhone unter Windows erscheint. Wähle unten deine Meeting-App und stelle die oben gezeigte CamOnPhone-Kamera, das Mikrofon und den Lautsprecher ein.

### Microsoft Teams

Öffne in Teams für Windows Einstellungen und mehr → Einstellungen → Geräte. Wähle Kamera, Mikrofon und Lautsprecher. Wähle beim Beitritt Computeraudio.

### Jitsi Meet

Öffne das Meeting im Windows-Browser. Wähle in den Jitsi-Meet-Einstellungen unter Video die Kamera und unter Audio das Mikrofon und den Lautsprecher.

### Google Meet

Öffne Meet im Windows-Browser. Gehe vor oder während des Meetings zu Weitere Optionen → Einstellungen. Wähle die Kamera unter Video und Mikrofon und Lautsprecher unter Audio.

Erlaube dem Browser den Zugriff auf Kamera und Mikrofon. Wenn sich der Lautsprecher im Meeting nicht wählen lässt, stelle den Browser unter Windows-Einstellungen → System → Sound → Lautstärkemixer auf CamOnPhone Speaker ein.

<a id="audio-demo"></a>
## Ton in beide Richtungen

Aktiviere in CamOnPhone auf Android die Übertragung des Telefonmikrofons und die Wiedergabe des PC-Tons. Wähle den Lautsprechermodus, um das Meeting über dein Smartphone zu hören.

![Animierte Demo. Das Telefonmikrofon überträgt deine Stimme ins Meeting. Die Stimmen der anderen hörst du über dein Smartphone.](../assets/meeting-audio-de.gif)

Bitte jemanden im Meeting zu bestätigen, dass deine Stimme ankommt. Lass die Person dann sprechen und prüfe, ob du sie über dein Smartphone hörst.

### Das Smartphone als Mikrofon für Windows nutzen

Nutze dein Android-Smartphone als Mikrofon für Anrufe oder Sprachaufnahmen. Kopple es mit dem PC, aktiviere die Mikrofonfreigabe und wähle CamOnPhone Microphone als Eingang in deiner Windows-App.

### Das Smartphone als PC-Lautsprecher nutzen

Spiele Windows-Ton über den Lautsprecher deines Android-Smartphones ab. Aktiviere in CamOnPhone unter Android die PC-Tonwiedergabe und wähle den Lautsprecher. Wähle anschließend CamOnPhone Speaker als Ausgabe in Windows oder in der jeweiligen App.

## Windows-Treiber

Das Installationsprogramm registriert die virtuelle Kamera. CamOnPhone aktiviert sie, sobald das erste Bild vom Telefon eintrifft.

CamOnPhone Microphone überträgt deine Stimme ins Meeting. CamOnPhone Speaker leitet den Ton ans Telefon. Das Installationsprogramm enthält die signierte USB/IP-Komponente, mit der Windows diese Geräte verbindet. Bei der ersten Windows-Installation werden Kamera und Audio für alle Benutzer eingerichtet.

## Inhalt des Windows-Installationspakets

Das x64-Installationspaket für 0.0.2 Public Alpha enthält die .NET-Laufzeitumgebung sowie die Kamera- und Audiokomponenten für eine Offlineinstallation. Die Tabelle zeigt die ungefähren Größen im Download.

| Komponente | Downloadgröße |
| --- | ---: |
| .NET-10-Laufzeitumgebung, WinForms, Windows-API-Bibliotheken und Startprogramm | 55,46 MB |
| Signiertes USB/IP-Installationsprogramm für Audio in beide Richtungen | 26,08 MB |
| CamOnPhone-Audiohilfsprogramm | 0,44 MB |
| DLL für die virtuelle Kamera | 0,16 MB |
| CamOnPhone-Anwendung, Bilder und weitere Dateien | 1,58 MB |
| **Gesamt** | 83,73 MB |

[CamOnPhone · Einrichtungsanleitung öffnen](https://camonphone.com/de/#kurulum)
