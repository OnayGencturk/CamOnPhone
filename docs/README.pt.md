[English](../README.md) · [Türkçe](../docs/README.tr.md) · [Nederlands (België)](../docs/README.nl-be.md) · [Deutsch](../docs/README.de.md) · [Español](../docs/README.es.md) · **Português** · [Français](../docs/README.fr.md)

![CamOnPhone](../CamOnPhone-GitHub-Banner.png)

# CamOnPhone · Português

<a id="pt"></a>

Usa o teu telemóvel Android como webcam, microfone ou altifalante do PC. Escolhe os dispositivos CamOnPhone de que precisas no Windows ou usa os três no Teams, Jitsi Meet e Google Meet.

Escolhe a câmara frontal ou traseira. Pausa o vídeo no telemóvel para mostrar uma imagem fixa enquanto a conversa continua.

[**Descarregar para Windows**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Windows-0.0.2-alpha-x64.exe) · [**Descarregar o APK para Android**](https://github.com/OnayGencturk/CamOnPhone/releases/download/v0.0.2-alpha/CamOnPhone-Android-0.0.2-alpha.apk) · [Novidades](https://camonphone.com/pt/updates/)

<p>
  <a href="../assets/windows-pt.webp"><img src="../assets/windows-pt.webp" alt="CamOnPhone para Windows com CamOnPhone Microphone e CamOnPhone Speaker selecionados." width="560"></a>
  <a href="../assets/android-pt.webp"><img src="../assets/android-pt.webp" alt="Ecrã do CamOnPhone no Android com emparelhamento por QR e controlos de áudio." width="230"></a>
</p>

- **Áudio bidirecional** · Usa o microfone do telemóvel. Podes alternar entre o auscultador e o altifalante durante a ligação.
- **Câmara frontal e traseira** · Escolhe a câmara frontal ou traseira. A webcam liga-se assim que aparece a imagem do telemóvel.
- **Emparelhamento por QR** · Lê o código do Windows uma vez por sessão. O CamOnPhone usa Wi-Fi Direct e tenta restabelecer a ligação após uma interrupção breve.

## Configuração

1. **Configurar o Windows** · Abre o instalador para Windows, clica em Instalar CamOnPhone e confirma a autorização de administrador. O CamOnPhone abre quando a instalação termina. Depois, podes abri-lo pelo menu Iniciar.
2. **Configurar o Android** · Abre o APK para Android e segue os passos. Permite o acesso à câmara e a dispositivos Wi-Fi próximos para emparelhar. Dá acesso ao microfone para enviares a tua voz.
3. **Emparelhamento por QR** · Abre o ecrã de emparelhamento no Windows e lê o código QR com o CamOnPhone no Android. Confirma a ligação no telemóvel.
4. **Confirma a imagem no Windows** · Quando aparecer a imagem no PC, escolhe CamOnPhone como câmara na aplicação de reuniões.
5. **Escolher os dispositivos da reunião** · Abre as definições de áudio e vídeo da tua aplicação de reuniões e escolhe estes dispositivos.

- **Câmara** · CamOnPhone
- **Microfone** · CamOnPhone Microphone
- **Altifalante** · CamOnPhone Speaker

[**Configura a tua aplicação de reuniões · Microsoft Teams, Jitsi Meet, Google Meet**](#meetings)

<img src="../assets/windows-setup-pt.webp" width="346" height="125" alt="Janela de instalação com o botão Instalar CamOnPhone.">

<a id="meetings"></a>
## Usa o CamOnPhone nas tuas reuniões

Emparelha o telemóvel e espera que a imagem apareça no CamOnPhone para Windows. Encontra a tua aplicação de reuniões abaixo e escolhe a câmara, o microfone e o altifalante do CamOnPhone indicados acima.

### Microsoft Teams

No Teams para Windows, abre Definições e muito mais → Definições → Dispositivos. Seleciona a câmara, o microfone e o altifalante. Ao entrar, escolhe Áudio do computador.

### Jitsi Meet

Abre a reunião no navegador do Windows. Nas definições do Jitsi Meet, escolhe a câmara em Vídeo e o microfone e o altifalante em Áudio.

### Google Meet

Abre o Meet no navegador do Windows. Antes ou durante a reunião, abre Mais opções → Definições. Escolhe a câmara em Vídeo e o microfone e o altifalante em Áudio.

Permite ao navegador o acesso à câmara e ao microfone. Se a reunião não tiver seleção de altifalante, define CamOnPhone Speaker como saída do navegador em Definições do Windows → Sistema → Som → Misturador de volume.

<a id="audio-demo"></a>
## Áudio nos dois sentidos

No CamOnPhone para Android, ativa a partilha do microfone do telemóvel e a reprodução do áudio do PC. Escolhe o modo altifalante para ouvires a reunião pelo telemóvel.

![Demonstração animada. O microfone do telemóvel envia a tua voz para a reunião, e o telemóvel reproduz o áudio dos outros participantes.](../assets/meeting-audio-pt.gif)

Pede a alguém na reunião que confirme que te ouve. Depois pede-lhe que fale e confirma que a voz sai pelo telemóvel.

### Usa o telemóvel como microfone para Windows

Usa o teu telemóvel Android como microfone para chamadas ou gravações de voz. Emparelha-o com o PC, ativa a partilha do microfone e escolhe CamOnPhone Microphone como entrada na aplicação Windows.

### Usa o telemóvel como altifalante do PC

Ouve o áudio do Windows pelo altifalante do teu telemóvel Android. Ativa a reprodução de áudio do PC no CamOnPhone para Android e escolhe Altifalante. Depois seleciona CamOnPhone Speaker como saída no Windows ou na aplicação que reproduz o som.

## Controladores do Windows

O instalador regista a câmara virtual. O CamOnPhone ativa-a assim que recebe a primeira imagem do telemóvel.

CamOnPhone Microphone envia a tua voz para a reunião. CamOnPhone Speaker envia o áudio para o telemóvel. O instalador inclui o componente USB/IP assinado que o Windows usa para ligar estes dispositivos. A primeira instalação adiciona os componentes de câmara e áudio para todos os utilizadores do Windows.

## Conteúdo do instalador do Windows

O instalador x64 da versão 0.0.2 Public Alpha inclui o ambiente de execução do .NET e os componentes de câmara e áudio para instalação offline. A tabela apresenta os tamanhos aproximados no ficheiro descarregado.

| Componente | Tamanho da transferência |
| --- | ---: |
| Ambiente de execução do .NET 10, WinForms, bibliotecas da API do Windows e iniciador | 55,46 MB |
| Instalador USB/IP assinado para áudio bidirecional | 26,08 MB |
| Componente auxiliar de áudio do CamOnPhone | 0,44 MB |
| DLL da câmara virtual | 0,16 MB |
| Aplicação CamOnPhone, imagens e outros ficheiros | 1,58 MB |
| **Total** | 83,73 MB |

[CamOnPhone · Abrir o guia de configuração](https://camonphone.com/pt/#kurulum)
