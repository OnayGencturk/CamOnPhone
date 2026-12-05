[English](../README.md) · [Türkçe](../docs/README.tr.md) · [Nederlands (België)](../docs/README.nl-be.md) · [Deutsch](../docs/README.de.md) · **Español** · [Português](../docs/README.pt.md) · [Français](../docs/README.fr.md)

![CamOnPhone](../CamOnPhone-GitHub-Banner.png)

# CamOnPhone · Español

<a id="es"></a>

Usa tu móvil Android como webcam, micrófono o altavoz del PC. Elige los dispositivos CamOnPhone que necesites en Windows o usa los tres en Teams, Jitsi Meet y Google Meet.

Elige la cámara frontal o trasera. Pausa el vídeo desde el móvil para mostrar una imagen fija mientras sigue la conversación.

[**Descargar para Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [**Descargar el APK de Android**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk) · [Novedades](https://camonphone.com/es/updates/)

<p>
  <a href="../assets/windows-es.webp"><img src="../assets/windows-es.webp" alt="CamOnPhone para Windows con CamOnPhone Microphone y CamOnPhone Speaker seleccionados." width="560"></a>
  <a href="../assets/android-es.webp"><img src="../assets/android-es.webp" alt="Pantalla de CamOnPhone en Android con vinculación por QR y controles de audio." width="230"></a>
</p>

- **Audio bidireccional** · Habla por el micrófono del teléfono. Puedes cambiar entre el auricular y el altavoz durante la conexión.
- **Cámara frontal y trasera** · Elige la cámara frontal o trasera. La webcam se activa al aparecer la imagen del teléfono.
- **Vinculación con código QR** · Escanea el código de Windows una vez por sesión. CamOnPhone se conecta por Wi-Fi Direct y vuelve a intentarlo automáticamente tras un corte breve.

## Configuración

1. **Configurar Windows** · Abre el instalador de Windows, haz clic en Instalar CamOnPhone y acepta el aviso de administrador. CamOnPhone se abre cuando termina la instalación. Después puedes abrirlo desde el menú Inicio.
2. **Configurar Android** · Abre el APK de Android y sigue los pasos. Permite el acceso a la cámara y a dispositivos Wi-Fi cercanos para vincular. Concede acceso al micrófono para enviar tu voz.
3. **Vinculación con código QR** · Abre la pantalla de vinculación en Windows y escanea el código QR desde CamOnPhone en Android. Confirma la conexión en el móvil.
4. **Comprueba la imagen en Windows** · Cuando aparezca la imagen en el PC, elige CamOnPhone como cámara en tu aplicación de reuniones.
5. **Elegir los dispositivos de la reunión** · Abre los ajustes de audio y vídeo de tu aplicación de reuniones y elige estos dispositivos.

- **Cámara** · CamOnPhone
- **Micrófono** · CamOnPhone Microphone
- **Altavoz** · CamOnPhone Speaker

[**Configura tu aplicación de reuniones · Microsoft Teams, Jitsi Meet, Google Meet**](#meetings)

<img src="../assets/windows-setup-es.webp" width="346" height="125" alt="Ventana del instalador con el botón Instalar CamOnPhone.">

<a id="meetings"></a>
## Usa CamOnPhone en tus reuniones

Vincula el móvil y espera a que aparezca la imagen en CamOnPhone para Windows. Busca tu aplicación de reuniones abajo y selecciona la cámara, el micrófono y el altavoz de CamOnPhone indicados arriba.

### Microsoft Teams

En Teams para Windows, abre Configuración y más → Configuración → Dispositivos. Elige la cámara, el micrófono y el altavoz. Al unirte, selecciona Audio del equipo.

### Jitsi Meet

Abre la reunión en el navegador de Windows. En los ajustes de Jitsi Meet, elige la cámara en Vídeo y el micrófono y el altavoz en Audio.

### Google Meet

Abre Meet en el navegador de Windows. Antes de entrar o durante la reunión, abre Más opciones → Configuración. Elige la cámara en Vídeo y el micrófono y el altavoz en Audio.

Da permiso al navegador para usar la cámara y el micrófono. Si la reunión no ofrece un selector de altavoz, asigna CamOnPhone Speaker al navegador en Configuración de Windows → Sistema → Sonido → Mezclador de volumen.

<a id="audio-demo"></a>
## Audio bidireccional

En CamOnPhone para Android, activa el envío del micrófono del móvil y la reproducción del audio del PC. Elige el modo altavoz para oír la reunión por el móvil.

![Demostración animada. El micrófono del móvil envía tu voz a la reunión y el móvil reproduce el audio de los demás participantes.](../assets/meeting-audio-es.gif)

Pide a alguien en la reunión que confirme que te oye. Luego pídele que hable y comprueba que su voz sale por el móvil.

### Usa tu móvil como micrófono para Windows

Usa tu móvil Android como micro para llamadas o grabaciones de voz. Vincúlalo con tu PC, activa el micrófono del móvil y elige CamOnPhone Microphone como entrada en tu aplicación de Windows.

### Usa tu móvil como altavoz del PC

Reproduce el audio de Windows en el altavoz de tu móvil Android. Activa la reproducción de audio del PC en CamOnPhone para Android y elige Altavoz. Después selecciona CamOnPhone Speaker como salida en Windows o en la aplicación que reproduce el sonido.

## Controladores de Windows

El instalador registra la cámara virtual. CamOnPhone la activa al recibir la primera imagen del teléfono.

CamOnPhone Microphone envía tu voz a la reunión. CamOnPhone Speaker envía el audio al teléfono. El instalador incluye el componente USB/IP firmado que Windows usa para conectar estos dispositivos. La primera instalación añade los componentes de cámara y audio para todos los usuarios de Windows.

## Contenido del instalador de Windows

El instalador x64 de 0.0.2 Public Alpha incluye el entorno de ejecución de .NET y los componentes de cámara y audio para la instalación sin conexión. La tabla indica los tamaños aproximados dentro de la descarga.

| Componente | Tamaño de descarga |
| --- | ---: |
| Entorno de ejecución de .NET 10, WinForms, bibliotecas de la API de Windows y lanzador | 55,46 MB |
| Instalador USB/IP firmado para audio bidireccional | 26,08 MB |
| Componente auxiliar de audio de CamOnPhone | 0,44 MB |
| DLL de la cámara virtual | 0,16 MB |
| Aplicación CamOnPhone, imágenes y otros archivos | 1,58 MB |
| **Total** | 83,73 MB |

[CamOnPhone · Abrir la guía de configuración](https://camonphone.com/es/#kurulum)
