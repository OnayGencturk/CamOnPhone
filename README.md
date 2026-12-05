**English** · [Türkçe](docs/README.tr.md) · [Nederlands (België)](docs/README.nl-be.md) · [Deutsch](docs/README.de.md) · [Español](docs/README.es.md) · [Português](docs/README.pt.md) · [Français](docs/README.fr.md)

![CamOnPhone](CamOnPhone-GitHub-Banner.png)

# CamOnPhone

**Use your phone as a camera for Windows 11.** Use your Android phone as a webcam, a PC microphone or a PC loudspeaker. Choose the CamOnPhone devices you need in Windows, or use all three together in Teams, Jitsi Meet and Google Meet.

**0.0.2 Public Alpha** · [Windows 11 x64](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [Android 10+](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk) · [Release notes](https://github.com/OnayGencturk/CamOnPhone/releases/tag/v0.0.2-alpha) · [Updates](https://camonphone.com/updates/)

CamOnPhone connects over Wi-Fi Direct. Use **Pause video** on the phone to show a static image while audio continues.

## Quick start

1. Install CamOnPhone on your Windows PC and Android phone using both downloads above.
2. Select **Connect phone** on the PC. In CamOnPhone on Android, tap **Scan PC QR code** and scan the code on the Windows screen.
3. When the phone preview appears, select **CamOnPhone** as the camera, **CamOnPhone Microphone** as the microphone, and **CamOnPhone Speaker** as the speaker in your meeting app.

[Setup for Microsoft Teams, Jitsi Meet, and Google Meet](#meetings) · [Watch the two-way audio demo](#audio-demo)

<a id="en"></a>

Use your smartphone as a camera for video calls. Install CamOnPhone on your Windows PC and Android phone, scan the pairing QR code, then select the CamOnPhone camera, microphone, and speaker in your meeting app.

[**Download for Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [**Download the Android APK**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk)

<p>
  <a href="assets/windows-en.webp"><img src="assets/windows-en.webp" alt="CamOnPhone for Windows with CamOnPhone Microphone and CamOnPhone Speaker selected." width="560"></a>
  <a href="assets/android-en.webp"><img src="assets/android-en.webp" alt="The CamOnPhone Android screen with QR pairing and audio controls." width="230"></a>
</p>

- **Two-way audio** · Send your voice through the phone microphone. Choose the earpiece or loudspeaker for incoming audio, even while connected.
- **Front and rear camera** · Choose the front or rear lens. The webcam starts automatically when the phone picture appears.
- **QR pairing** · Scan the Windows code once per session. CamOnPhone connects over Wi-Fi Direct and retries automatically after a brief interruption.

## Set-up

1. **Set up Windows** · Open the Windows installer, click Install CamOnPhone and approve the administrator prompt. CamOnPhone opens when installation is complete. After that, open it from the Start menu.
2. **Set up Android** · Open the Android APK and follow the installation prompts. Allow camera and nearby Wi-Fi access for pairing. Enable microphone access to send your voice.
3. **QR pairing** · Open the pairing screen on Windows and scan its QR code from CamOnPhone on Android. Confirm the connection on your phone.
4. **Check the picture on Windows** · Once the picture appears on the PC, the virtual webcam is ready to select in your meeting app.
5. **Choose devices for your meeting** · Open the audio and video settings in your meeting app and select these devices.

- **Camera** · CamOnPhone
- **Microphone** · CamOnPhone Microphone
- **Speaker** · CamOnPhone Speaker

[**Find your meeting app · Microsoft Teams, Jitsi Meet, Google Meet**](#meetings)

<img src="assets/windows-setup-en.webp" width="346" height="125" alt="The CamOnPhone installer window with the Install CamOnPhone button.">

<a id="meetings"></a>
## Set up CamOnPhone for meetings

Pair your phone and wait for its picture to appear in CamOnPhone on Windows. Choose your meeting app below and select the CamOnPhone camera, microphone and speaker listed above.

### Microsoft Teams

In Teams for Windows, open Settings and more → Settings → Devices. Set the camera, microphone and speaker. Choose Computer audio when you join.

### Jitsi Meet

Open the meeting in your Windows browser. In Jitsi Meet settings, choose the camera under Video and the microphone and speaker under Audio.

### Google Meet

Open Meet in your Windows browser. Before or during a call, open More options → Settings. Use Video for the camera and Audio for the microphone and speaker.

Allow camera and microphone access when the browser asks. If your meeting has no speaker selector, route your browser to CamOnPhone Speaker in Windows Settings → System → Sound → Volume mixer.

<a id="audio-demo"></a>
## Two-way audio

In CamOnPhone on Android, turn on phone microphone sharing and playback of PC audio. Select Speaker mode to hear the meeting through the phone speaker.

![Animated demo. Your phone microphone sends your voice to the call, and the other participants’ audio plays on your phone.](assets/meeting-audio-en.gif)

Ask someone in the call to confirm they hear you, then have them speak so you can check that their voice comes through your phone.

### Use your phone as a microphone for Windows

Use your Android phone as a mic for calls or voice recording. Pair it with your PC, enable phone microphone sharing and select CamOnPhone Microphone as the input in your Windows app.

### Use your phone as a speaker for your PC

Play Windows audio through your Android phone’s loudspeaker. Enable PC audio playback in CamOnPhone on Android, select Speaker, then choose CamOnPhone Speaker as the output in Windows or in the app playing the sound.

## Windows drivers

The installer registers the virtual camera. CamOnPhone enables it after the first image arrives from your phone.

CamOnPhone Microphone carries your voice to the call. CamOnPhone Speaker sends the call audio to your phone. The installer includes the signed USB/IP component Windows uses to connect these devices. The first Windows installation adds the camera and audio components for all users.

## What's in the Windows installer

The x64 installer for 0.0.2 Public Alpha includes the .NET runtime and the camera and audio components for offline installation. Sizes below are approximate and refer to the download.

| Component | Download size |
| --- | ---: |
| .NET 10 runtime, WinForms, Windows API libraries and launcher | 55.46 MB |
| Signed USB/IP installer for two-way audio | 26.08 MB |
| CamOnPhone audio helper | 0.44 MB |
| Virtual camera DLL | 0.16 MB |
| CamOnPhone app, images and other files | 1.91 MB |
| **Total** | 84.06 MB |

[CamOnPhone · Open the set-up guide](https://camonphone.com/#kurulum)
