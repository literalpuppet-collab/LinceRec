<p align="center">
  <img src="logo.png" alt="Logo do LinceRec" width="120">
</p>

<h1 align="center">LinceRec <sub>v1.6 beta</sub></h1>

<p align="center">
  Gravador de tela leve para Windows, feito em Python e pensado para jogos.<br>
  Com contador de FPS, gravação de áudio, sem limite de tempo e com o FPS do jogo acompanhado de perto.
</p>

> ⚠️ **Versão beta (v1.6).** Ainda em testes: pode haver bugs. Se encontrar algum, abra uma *issue*.

## O que é

O LinceRec é um gravador de tela inspirado no Fraps. Ele foi feito para computadores modestos: usa o codificador de vídeo da placa (Intel Quick Sync, NVIDIA NVENC ou AMD AMF) quando possível e só recorre ao processador quando não há outra opção.

## Recursos

- 🎮 **Grava a tela inteira ou só uma janela**, como a janela do jogo.
- 🪟 **Janela redimensionada sem problemas:** o vídeo mantém o tamanho inicial e a imagem é ajustada, com barras pretas se a proporção mudar, sem cortar nada.
- 📈 **Acompanha o FPS do jogo.** Quando a imagem muda, ele grava. Se o jogo cair para 22 FPS, o vídeo acompanha, sem repetir quadros.
- ⚡ **Codificação por hardware** (Quick Sync, NVENC e AMF), com recurso por CPU (x264) se nada disso funcionar.
- ⌨️ **Atalho global configurável** (padrão `F9`), que funciona com o jogo em primeiro plano. Aceita combinações com `Ctrl`, `Alt` e `Shift`.
- 🔊 **Aviso sonoro** ao iniciar e ao parar a gravação.
- 🔢 **Contador de FPS** no canto da tela, que aparece assim que o programa abre, fica **vermelho enquanto grava** e **não aparece no vídeo**. Dá para ligar, desligar e escolher o canto.
- 🔊 **Gravação de áudio:** som do sistema, microfone ou os dois juntos, direto no vídeo. Também há o modo **Somente áudio** (arquivo `.m4a`).
- 🔀 **Alt+Tab sem dor de cabeça:** escolha o que acontece com a janela gravada quando você troca de janela: **congelar a imagem** (o vídeo segura o último quadro) ou **continuar em segundo plano**. Dá para trocar a opção até durante a gravação.
- 🎯 **Áudio sincronizado:** cada quadro do vídeo e cada trecho de áudio são marcados com a hora real do computador, e o programa corrige a pequena diferença de relógio da placa de som em gravações longas. Há também um **ajuste manual em milissegundos**.
- 🕒 **Sem limite de tempo** por gravação.
- 💾 Vídeos em **MP4**, salvos em partes, o que reduz a chance de perder tudo se o computador travar.
- 🔢 Limite de **30 ou 60 FPS** e contador de FPS da gravação na própria janela.
- 📁 Escolha da pasta de destino (padrão: `Vídeos\Gravador`).

> O contador mostra a taxa de quadros **da janela ou da tela escolhida**, não lê o FPS por dentro do jogo como o Fraps. O LinceRec não tira capturas de tela.

## Requisitos

- Windows 10 (versão 1903 ou mais recente) ou Windows 11. A gravação de janelas usa a captura de janelas do próprio Windows.
- [Python](https://www.python.org/downloads/) 3.9 ou mais recente, com o lançador `py` (só para rodar pelo código ou compilar).

## Como usar

### Opção 1: baixar o programa pronto

1. Baixe o `LinceRec.exe` na página de [Releases](../../releases).
2. Abra o programa, escolha **O que gravar** e aperte **Gravar** ou o atalho.

### Opção 2: rodar pelo código

```
py -m pip install --upgrade imageio-ffmpeg windows-capture soundcard
py gravador.py
```

### Opção 3: gerar o `.exe`

Dê dois cliques no `build.bat`. O programa fica em `dist\LinceRec.exe`.

## Dicas para jogos

- Em computadores mais fracos, comece com **30 FPS**.
- Se a gravação sair preta ou sem imagem, rode o jogo em **modo janela sem bordas** (ou "tela cheia sem bordas") e abra o LinceRec como administrador.
- Para gravar uma janela que não é a que você está usando (por exemplo, um vídeo em outro monitor), escolha **Alt+Tab → Continuar em segundo plano**.
- Se o jogo estiver na janela e a imagem não aparecer, grave a **tela inteira** em vez da janela.

## Limitações conhecidas

- O contador mede os quadros da janela ou da tela escolhida, não o FPS interno do jogo. Em jogos em tela cheia exclusiva ele pode não aparecer por cima do jogo.
- O contador também gasta um pouco do computador. Em PCs fracos, desligue-o se notar perda de desempenho.
- Durante a gravação da **tela inteira**, o contador mostra o FPS **gravado**, limitado pelo FPS máximo escolhido.
- O áudio é gravado separado e juntado ao vídeo ao parar, o que pode levar alguns segundos em gravações longas. Se ainda notar diferença entre som e imagem, use o **Ajuste áudio** (valor positivo atrasa o áudio, negativo adianta).
- **Congelar a imagem** é o padrão e não mexe em nada no jogo. Em **Continuar em segundo plano**, o resultado depende do jogo: muitos pausam ou reduzem a imagem quando perdem o foco. Se o jogo for minimizado, o LinceRec o sobe atrás das outras janelas, sem tirar o foco de você. Em jogos em tela cheia exclusiva isso pode piscar a tela ou trazer o jogo de volta; nesse caso, o programa desiste sozinho e passa a congelar a imagem.
- Jogos em **tela cheia exclusiva** podem não enviar imagem para a captura de janela. Use o modo janela sem bordas.
- Em alguns computadores, o Windows desenha uma borda amarela em volta da janela capturada. Quando o sistema permite, o LinceRec a oculta.
- O executável **não tem assinatura digital**, então o Windows pode mostrar um aviso de segurança na primeira vez que for aberto.

## Solução de problemas

Se a gravação falhar, o motivo aparece na janela do programa. O registro completo fica em `ultimo_log.txt`, na pasta dos vídeos. Anexe esse arquivo ao abrir uma *issue*.

## Estrutura do projeto

| Arquivo | Função |
|---|---|
| `gravador.py` | Interface, atalho, gravação de tela inteira |
| `janela.py` | Gravação de uma janela específica |
| `audio.py` | Gravação do som do sistema e do microfone |
| `contador.py` | Contador de FPS (medidor e overlay) |
| `build.bat` | Gera o `LinceRec.exe` com o PyInstaller |
| `logo.png` / `logo.ico` | Logo do app e ícone do executável |

## Tecnologias e créditos

- [FFmpeg](https://ffmpeg.org/), distribuído pelo pacote [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg)
- [windows-capture](https://github.com/NiiightmareXD/windows-capture), para a captura de janelas
- [SoundCard](https://github.com/bastibe/SoundCard), para a captura de áudio
- [PyInstaller](https://pyinstaller.org/), para gerar o executável
- Interface feita com Tkinter

## Contribuindo

Sugestões, relatos de erro e *pull requests* são bem-vindos. Ao relatar um erro, informe a versão do Windows, a placa de vídeo e o jogo usado.
