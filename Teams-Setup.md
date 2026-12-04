# How to use your Android phone as a camera and microphone in Microsoft Teams

[Meeting setup in seven languages, including Jitsi Meet and Google Meet](Meeting-Setup.md)

CamOnPhone turns an Android phone into a wireless webcam with two-way audio for Teams on Windows. Speak into the phone microphone and hear the other participants through the phone speaker.

![Animated audio routing diagram. Your voice travels from the phone microphone to the Teams meeting. The other participants’ voices travel from Teams to your phone speaker.](CamOnPhone-Two-Way-Audio.gif)

## 1. Install CamOnPhone on both devices

- **Windows 11 x64.** Run the Windows installer and approve the administrator prompt. It installs the virtual camera and the audio components. Open CamOnPhone from the Start menu after installation.
- **Android 10 or later.** Install the Android APK and open CamOnPhone. Allow camera and nearby Wi-Fi access for pairing and microphone access for calls.

[Download the Windows installer and Android APK](https://github.com/OnayGencturk/CamOnPhone/releases/tag/v0.0.1-alpha)

## 2. Pair your phone and enable audio

1. In CamOnPhone on Windows, select **Connect phone** to show the QR code.
2. In CamOnPhone on Android, turn on **Send phone microphone** and **Play PC audio on phone**. Choose **Speaker** under **Audio output** to use the phone’s loudspeaker.
3. Tap **Scan PC QR code**, scan the Windows code, and approve the Wi-Fi connection prompt if shown. Keep CamOnPhone open on both devices.
4. Wait for the phone picture to appear in CamOnPhone on Windows. CamOnPhone activates the virtual webcam when it receives the first picture.

## 3. Select CamOnPhone in Teams

Open the Teams desktop app on Windows. Go to **Settings and more (…) → Settings → Devices** and choose the following devices. If Teams offers an audio source on the pre-join screen, choose **Computer audio** to use the CamOnPhone devices registered in Windows.

| Teams setting | Select | What it does |
| --- | --- | --- |
| Camera | **CamOnPhone** | Shows the phone camera in the meeting. |
| Microphone | **CamOnPhone Microphone** | Sends your voice from the phone to the meeting. |
| Speaker | **CamOnPhone Speaker** | Plays the meeting audio through the phone. |

[Microsoft Teams device settings](https://support.microsoft.com/en-us/teams/notifications-settings/manage-your-device-settings-in-microsoft-teams)

## 4. Check both directions in a call

Join a meeting with a second participant. Turn on your camera and unmute your microphone. Take turns speaking so you can check each audio direction independently.

1. **Your voice → Teams.** Speak into the Android phone. Ask the other participant to confirm that they hear you.
2. **Teams → your phone.** Ask the other participant to speak. You should hear their voice from your phone’s speaker.

For a quick playback check before the meeting, use **Test speaker** in CamOnPhone on Windows. If you also hear the call through the PC, check that Teams has **CamOnPhone Speaker** selected and mute audio on any additional device joined to the same meeting. Keep the phone speaker at a comfortable volume to reduce acoustic echo.

If Teams cannot see the CamOnPhone devices, check that pairing is active, both audio options are enabled on Android, and the camera picture is visible in the Windows app. Reopen Teams after the Windows installation if its device list was already open.

[Back to CamOnPhone](README.md) · [CamOnPhone website](https://camonphone.com/)
