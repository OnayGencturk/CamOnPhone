[English](../README.md) · [Türkçe](../docs/README.tr.md) · [Nederlands (België)](../docs/README.nl-be.md) · [Deutsch](../docs/README.de.md) · [Español](../docs/README.es.md) · [Português](../docs/README.pt.md) · **Français**

![CamOnPhone](../CamOnPhone-GitHub-Banner.png)

# CamOnPhone · Français

<a id="fr"></a>

Utilise ton téléphone Android comme webcam, micro ou haut-parleur du PC. Choisis les périphériques CamOnPhone dont tu as besoin dans Windows ou utilise les trois dans Teams, Jitsi Meet et Google Meet.

Choisis la caméra avant ou arrière. Mets la vidéo en pause sur le téléphone pour afficher une image fixe pendant la conversation.

[**Télécharger pour Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [**Télécharger l’APK Android**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk) · [Nouveautés](https://camonphone.com/fr/updates/)

<p>
  <a href="../assets/windows-fr.webp"><img src="../assets/windows-fr.webp" alt="CamOnPhone pour Windows avec CamOnPhone Microphone et CamOnPhone Speaker sélectionnés." width="560"></a>
  <a href="../assets/android-fr.webp"><img src="../assets/android-fr.webp" alt="L’écran de CamOnPhone sur Android avec l’association QR et les réglages audio." width="230"></a>
</p>

- **Audio bidirectionnel** · Parlez avec le micro du téléphone. Vous pouvez choisir l’écouteur ou le haut-parleur pendant la connexion.
- **Caméras avant et arrière** · Choisissez la caméra avant ou arrière. La webcam s’active dès que l’image du téléphone s’affiche.
- **Association par code QR** · Scannez le code Windows une fois par session. CamOnPhone utilise Wi-Fi Direct et tente de se reconnecter automatiquement après une courte coupure.

## Installation

1. **Configurer Windows** · Ouvre le programme d’installation de la version Windows, clique sur Installer CamOnPhone et accepte la demande d’autorisation administrateur. CamOnPhone s’ouvre à la fin de l’installation. Par la suite, ouvre-le depuis le menu Démarrer.
2. **Configurer Android** · Ouvre l’APK Android et suis les étapes. Autorise l’accès à la caméra et aux appareils Wi-Fi à proximité pour l’association. Autorise le micro pour transmettre ta voix.
3. **Association par code QR** · Ouvre l’écran d’association sur Windows et scanne son code QR avec CamOnPhone sur Android. Confirme la connexion sur le téléphone.
4. **Vérifier l’image sous Windows** · Dès que l’image apparaît sur le PC, choisissez CamOnPhone comme caméra dans votre application de réunion.
5. **Choisir les périphériques de réunion** · Ouvre les paramètres audio et vidéo de ton application de réunion et choisis ces périphériques.

- **Caméra** · CamOnPhone
- **Microphone** · CamOnPhone Microphone
- **Haut-parleur** · CamOnPhone Speaker

[**Configurer ton application de réunion · Microsoft Teams, Jitsi Meet, Google Meet**](#meetings)

<img src="../assets/windows-setup-fr.webp" width="346" height="125" alt="Fenêtre d’installation avec le bouton Installer CamOnPhone.">

<a id="meetings"></a>
## Utilise CamOnPhone pour tes réunions

Associe ton téléphone et attends que son image apparaisse dans CamOnPhone sous Windows. Repère ton application ci-dessous et sélectionne la caméra, le micro et le haut-parleur CamOnPhone indiqués plus haut.

### Microsoft Teams

Dans Teams pour Windows, ouvre Paramètres et plus → Paramètres → Appareils. Choisis la caméra, le micro et le haut-parleur. Au moment de rejoindre la réunion, choisis Audio de l’ordinateur.

### Jitsi Meet

Ouvre la réunion dans ton navigateur sous Windows. Dans les paramètres de Jitsi Meet, choisis la caméra dans Vidéo et le micro et le haut-parleur dans Audio.

### Google Meet

Ouvre Meet dans ton navigateur sous Windows. Avant ou pendant la réunion, ouvre Plus d’options → Paramètres. Choisis la caméra dans Vidéo et le micro et le haut-parleur dans Audio.

Autorise le navigateur à accéder à la caméra et au micro. Si la réunion ne propose pas de choix de haut-parleur, sélectionne CamOnPhone Speaker comme sortie du navigateur dans Paramètres Windows → Système → Son → Mélangeur de volume.

<a id="audio-demo"></a>
## Audio bidirectionnel

Dans CamOnPhone sur Android, active le partage du micro du téléphone et la lecture du son du PC. Choisis le mode haut-parleur pour écouter la réunion sur ton téléphone.

![Démo animée. Le micro du téléphone transmet ta voix à la réunion, et le téléphone diffuse le son des autres participants.](../assets/meeting-audio-fr.gif)

Demande à quelqu’un dans la réunion de confirmer qu’il t’entend. Demande-lui ensuite de parler et vérifie que sa voix sort de ton téléphone.

### Utilisez votre téléphone comme micro pour Windows

Utilisez le micro de votre téléphone Android pour les appels ou les enregistrements vocaux. Associez-le au PC, activez le partage du micro et choisissez CamOnPhone Microphone comme entrée dans votre application Windows.

### Utilisez votre téléphone comme haut-parleur du PC

Écoutez le son de Windows sur le haut-parleur de votre téléphone Android. Activez la lecture du son du PC dans CamOnPhone sur Android et sélectionnez Haut-parleur. Choisissez ensuite CamOnPhone Speaker comme sortie dans Windows ou dans l’application audio.

## Pilotes Windows

Le programme d’installation enregistre la caméra virtuelle. CamOnPhone l’active dès réception de la première image du téléphone.

CamOnPhone Microphone transmet votre voix à la réunion. CamOnPhone Speaker envoie le son vers votre téléphone. Le programme d’installation inclut le composant USB/IP signé que Windows utilise pour connecter ces périphériques. La première installation ajoute les composants caméra et audio pour tous les utilisateurs de Windows.

## Contenu du programme d’installation Windows

Le programme d’installation x64 de la version 0.0.2 Public Alpha contient l’environnement d’exécution .NET et les composants de caméra et d’audio pour l’installation hors ligne. Le tableau indique leurs tailles approximatives dans le fichier téléchargé.

| Composant | Taille au téléchargement |
| --- | ---: |
| Environnement d’exécution .NET 10, WinForms, bibliothèques d’API Windows et lanceur | 55,46 MB |
| Programme d’installation USB/IP signé pour l’audio bidirectionnel | 26,08 MB |
| Utilitaire audio CamOnPhone | 0,44 MB |
| DLL de la caméra virtuelle | 0,16 MB |
| Application CamOnPhone, images et autres fichiers | 1,58 MB |
| **Total** | 83,73 MB |

[CamOnPhone · Ouvrir le guide d’installation](https://camonphone.com/fr/#kurulum)
