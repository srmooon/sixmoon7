# sixmoon 8

![sixmoon 8](shots/en/home.png)

**[⬇ Download for Windows](https://github.com/srmooon/sixmoon7/releases/latest/download/sixmoon-setup.exe)** · **[⬇ Download for Linux (AMD)](https://github.com/srmooon/sixmoon7/releases/latest/download/sixmoon-linux-amd.tar.gz)** · [sixmoon.org](https://sixmoon.org)

**[English](#english)** · **[Português (Brasil)](#português-brasil)** · **[Español](#español)**

---

## English

**sixmoon 8** is **srmoon**'s project that runs Xbox Series games on PC, from your own dump. It is the biggest update in sixmoon's history: its new engine, **Motor Sixmoon**, prepares on your PC a version of the game made for PC, with more fps, less memory and faster loading. The cloud, a ranking, a mods store, 62 minigames and the launcher are on top.

- **Download:** `sixmoon-setup.exe` from this repository's [Releases](https://github.com/srmooon/sixmoon7/releases/latest). It is only the installer: it fetches the newest sixmoon from the project's own releases at https://git.sixmoon.org/SrMoon/sixmoon8/releases and installs it.
- **Site:** https://sixmoon.org (requirements, "Can my PC run it?" and the live ranking)
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): report bugs, ask for help, follow the news and talk to srmoon directly.

### What is new in 8.0

- **Motor Sixmoon, a new engine:** it prepares on your PC a version of the game made for PC, which draws each frame straight on your card. On our test PC, same scene and settings: 7.9 ran at 48 to 55 fps, 8.0 at 66 to 72; loading to the city went from 55 to 32 seconds. If it does not open on your PC, sixmoon opens with 7.9's engine by itself.
- **Everything starts at the least memory and processor**, and the new **F1 > Performance** tab shows what the game uses live and lets you raise it, with a processor saver for weak processors.
- **An honest Benchmark:** when you apply it, Light and the Performance tab go back to their defaults, as in the test, so the fps in the game is the fps it measured.
- **12 new 3D minigames with their own music** (62 in all), a new loading screen with music and a progress bar, and dozens of crash fixes.
- **AMD cards:** a new engine of its own on Windows, for RX 6000, 7000 and 9000.
- **The internet once every 24 hours:** when you press PLAY, sixmoon checks a key with its server; without the internet it opens for up to 24 hours since it last connected.
- The shaders are prepared again once, for the new engine. Saves, settings and keys stay.

### From 7.0

- **DLSS 5 (experimental):** NVIDIA's AI reworks the light and detail of the finished picture. Off by default; RTX cards, driver 616.56 or newer. NVIDIA supports it on RTX 50 only: on RTX 20 to 40 it runs with a file modified by the community. Tested on an RTX 5090 only.
- **A sharper picture:** sharper ground, walls and clothes with DLSS, and a soft picture filter. Both can be turned off in F1.
- **Three Benchmarks:** FPS, Beauty and DLSS 5, and any setting tested can be used.
- **Verify the integrity of the files:** finds the file of your copy that is missing or damaged.
- **Stream chat in the game:** Twitch, Kick and YouTube together.
- **The launcher opens better:** an opening screen, less waiting, one window only, a button to hide it next to the clock and a volume button.
- **It is sixmoon 7 now:** the shortcut is renamed by itself; saves, settings and the install folder stay. The shaders are prepared again once.

### From 6.1

- **NVIDIA, AMD and Intel, each with its own build:** the installer and the update bring all three, and the launcher opens your card's by itself (its tag beside the 7: NVIDIA green, AMD red, Intel blue), with buttons to switch. Saves, settings and achievements are shared.
  - **NVIDIA:** DLSS, frame generation up to 6x, Reflex.
  - **AMD:** Radeon RX 6000 or newer, FSR 4 / FSR 3.1 with 2x frame generation, and Radeon fixes.
  - **Intel:** Intel Arc, XeSS, XeSS frame generation up to 4x, XeLL.
  - If something goes wrong on your card, use **Send log** in the launcher.
- **A tutorial in the launcher:** bubbles that show each part, with Next, Back and Skip.

### From 6.0

- **Minigames while the shaders are prepared:** six games and a 71-question quiz in the preparation window; the game starts by itself at the end. A sixmoon idea: we know of no other port that has it.
- **Fewer memory crashes:** the game's memory is used bit by bit, so it no longer closes with a small or disabled page file. The launcher warns under 16 GB of RAM.
- **It is sixmoon 6 now:** the shortcut is renamed by itself; saves, settings and the install folder stay.

### From 5.0

- **Faster shaders:** new clean-up passes in the shader translator, brought in by **MrKitanoX**. On an RTX 5060 Ti (Series S profile, 1080p, DLSS Quality), from 31-33 to 37-39 fps.
- **Checked on every shader:** each of the game's 26,000 shaders is run before and after the passes by the shader oracle.
- **It is sixmoon 5 now:** the shortcut is renamed by itself; saves, settings and the install folder stay.

### From 4.0

- **More fps on a weaker processor:** with 6 cores, from 41 to 50 fps in our test.
- **Fewer big freezes:** shaders the driver lost are found and made again before you play.
- **Cheats rebuilt:** a teleport that lands on the ground, weapons, vehicles, character, clothes, body shape, world and camera.
- **Everyone's progress:** the ranking shows how far each player has got.
- **Saves** are written without stopping the game.

### From 3.0

- **A new look:** the moon behind every page, one thin dock of icons, your Discord account at its foot; the in-game F1 and F4 in the same style.
- **Saves in the cloud:** log in with Discord; every save goes up without holding the game and comes down on another PC. It can be turned off.
- **Ranked playthrough and ranking:** from zero to the end on sixmoon, no cheats or mods, checked by the server. Three lists: most achievements, fastest platinum and speedrun.
- **Mods store:** community mods, checked by the team, installed in one click (only the exact file that was checked).
- **Cheats on F4 only**, with three warnings before they go on.

### Numbers

Same save, RTX 5090 + Ryzen 9 9950X3D, NVIDIA only:

|  | sixmoon 1.3 | sixmoon 7.9 | sixmoon 8 |
|---|---|---|---|
| 1440p, DLSS Quality, no frame generation | 34 fps | 48–55 fps | **66–72 fps** |
| game RAM | 27 GB | ~8.5 GB | ~9.5 GB |
| video memory | | 7.7 GB | **7.0 GB** |
| loading to the city | | 55 s | **32 s** |

### How to install

1. Download `sixmoon-setup.exe` from [Releases](https://github.com/srmooon/sixmoon7/releases/latest) and open it.
2. It downloads the newest sixmoon and installs it, with a "sixmoon 8" shortcut in the Start menu (and on the desktop if you want). Coming from sixmoon 7? From 7.9.1 its launcher offers **MOVE TO SIXMOON 8**; saves, settings and keys stay.
3. Open sixmoon 8, pick your copy of the game on **Home** and press **PLAY**.

### The launcher, page by page

#### Home
Play, the ranked playthrough, and what needs you now: an update, the recommended settings, your copy of the game.

![Home](shots/en/home.png)

#### Ranking
How far each player has got, most achievements, fastest platinum and speedrun, with your place. The top 3 by time needs a checked video.

![Ranking](shots/en/ranking.png)

#### Your account
Log in with Discord, the cloud switch, your ranked playthrough (start one, play it, see if it still counts) and deleting your account.

![Your account](shots/en/account.png)

#### Mods
The store (search, install, send your own mod with its GitHub link) and the mods installed. With a mod on, achievements are off.

![Mods](shots/en/mods.png)

#### Trophies
What you earned and what is left, with a bar and a filter.

![Trophies](shots/en/achieve.png)

#### Settings
The modes as cards (Quality, Balanced, Performance, Max performance, Portwatch test, Custom) and each setting by section: Picture, Light, On screen, System, Controls. The same as the F1 menu.

![Settings](shots/en/settings.png)

#### Controls
Mouse and keyboard or pad, the keys, keyboard driving, mouse sensitivity and the DualSense options.

![Controls](shots/en/controls.png)

#### Saves
Back up the save, the folders, a backup before every start, and going back to any kept one.

![Saves](shots/en/saves.png)

#### Cheats
They come with sixmoon and are on F4 while playing. With cheats on, achievements are off.

![Cheats](shots/en/cheats.png)

#### More
Controls, Requirements, Tools, What's new, Discord and About.

![More](shots/en/more.png)

#### Tools
Logs and sending the log to srmoon, the update check, the language (Português, English, Español), installing and shortcuts.

![Tools](shots/en/tools.png)

#### Requirements
What your PC needs, what this PC has, and the downloads the game uses.

![Requirements](shots/en/require.png)

### Requirements

- A graphics card with 6 GB of video memory or more: NVIDIA GeForce RTX 2060 or newer, AMD Radeon RX 6600 or newer, or Intel Arc. With less, the launcher warns you, but the game still starts.
- A processor with 6 cores (Ryzen 5 3600 / Core i5-10400). Weaker? Turn on the Processor saver in F1.
- Windows 10/11, 64-bit.
- The internet once every 24 hours.
- 16 GB of RAM at least, 32 GB recommended.
- Your own dump of the game (not included).

**Process name:** `sixmoon.exe`

---

## Português (Brasil)

O **sixmoon 8** é o projeto do **srmoon** que roda jogos de Xbox Series no PC, a partir do seu próprio dump. É o maior update da história do sixmoon: o motor novo, o **Motor Sixmoon**, prepara no seu PC uma versão do jogo feita para PC, com mais fps, menos memória e carregamento mais rápido. Por cima, a nuvem, um ranking, uma loja de mods, 62 minijogos e o launcher.

- **Download:** o `sixmoon-setup.exe` nas [versões (Releases)](https://github.com/srmooon/sixmoon7/releases/latest) deste repositório. Ele é só o instalador: baixa o sixmoon mais novo das versões do próprio projeto em https://git.sixmoon.org/SrMoon/sixmoon8/releases e instala.
- **Site:** https://sixmoon.org (requisitos, "Meu PC roda?" e o ranking ao vivo)
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): mande bugs, peça ajuda, acompanhe as novidades e fale direto com o srmoon.

### O que tem de novo no 8.0

- **Motor Sixmoon, um motor novo:** ele prepara no seu PC uma versão do jogo feita para PC, que desenha cada quadro direto na placa. No nosso PC de teste, mesma cena e mesmos gráficos: o 7.9 fazia 48 a 55 fps, o 8.0 faz 66 a 72; o carregamento até a cidade caiu de 55 para 32 segundos. Se ele não abrir no seu PC, o sixmoon abre sozinho com o motor do 7.9.
- **Tudo começa no mínimo de memória e processador**, e a aba nova **F1 > Desempenho** mostra ao vivo o que o jogo usa e deixa aumentar, com economia de processador para processador fraco.
- **Benchmark honesto:** ao aplicar, a Luz e a aba Desempenho voltam ao padrão, como no teste, para o fps no jogo ser o que ele mediu.
- **12 minijogos novos em 3D com música** (62 no total), tela de carregamento nova com música e barra de progresso, e dezenas de consertos de travamentos.
- **Placas AMD:** motor novo só para AMD no Windows, para RX 6000, 7000 e 9000.
- **Internet uma vez a cada 24 horas:** ao apertar JOGAR, o sixmoon confere uma chave no servidor; sem internet, ele abre por até 24 horas desde a última vez que conectou.
- Os shaders são preparados de novo uma vez, para o motor novo. Saves, ajustes e teclas ficam.

### Da 7.0

- **DLSS 5 (experimental):** a IA da NVIDIA refaz a luz e o detalhe da imagem pronta. Desligado por padrão; placas RTX, driver 616.56 ou mais novo. A NVIDIA só dá suporte na RTX 50: nas RTX 20 a 40 roda com um arquivo modificado pela comunidade. Testado só numa RTX 5090.
- **Imagem mais nítida:** chão, paredes e roupas mais nítidos com DLSS, e um filtro de imagem suave. Os dois desligam no F1.
- **Três Benchmarks:** FPS, Beleza e DLSS 5, e dá para usar qualquer configuração testada.
- **Verificar integridade dos arquivos:** acha o arquivo da sua cópia que falta ou está estragado.
- **Chat da live no jogo:** Twitch, Kick e YouTube juntos.
- **O launcher abre melhor:** tela de abertura, menos espera, uma janela só, botão para esconder perto do relógio e botão de volume.
- **Agora é sixmoon 7:** o atalho troca de nome sozinho; saves, configurações e a pasta de instalação ficam. Os shaders são preparados de novo uma vez.

### Da 6.1

- **NVIDIA, AMD e Intel, cada uma com a sua versão:** o instalador e a atualização trazem as três, e o launcher abre sozinho a da sua placa (a etiqueta ao lado do 7: NVIDIA verde, AMD vermelha, Intel azul), com botões para trocar. Saves, configurações e conquistas são os mesmos.
  - **NVIDIA:** DLSS, geração de quadros até 6x, Reflex.
  - **AMD:** Radeon RX 6000 ou mais nova, FSR 4 / FSR 3.1 com geração de quadros 2x, e consertos para Radeon.
  - **Intel:** Intel Arc, XeSS, geração de quadros do XeSS até 4x, XeLL.
  - Se algo der errado na sua placa, use **Enviar log** no launcher.
- **Um tutorial no launcher:** balões que mostram cada parte, com Próximo, Voltar e Pular.

### Da 6.0

- **Minijogos enquanto os shaders são preparados:** seis jogos e um quiz de 71 perguntas na janela da preparação; o jogo abre sozinho no fim. Ideia do sixmoon: não conhecemos outro port que tenha isso.
- **Menos travas de memória:** a memória do jogo é usada aos poucos, e ele não fecha mais com o arquivo de paginação pequeno ou desligado. O launcher avisa com menos de 16 GB de RAM.
- **Agora é sixmoon 6:** o atalho troca de nome sozinho; saves, configurações e a pasta de instalação ficam.

### Da 5.0

- **Shaders mais rápidos:** novos passes de limpeza no tradutor de shaders, trazidos pelo **MrKitanoX**. Numa RTX 5060 Ti (perfil Series S, 1080p, DLSS Qualidade), de 31-33 para 37-39 fps.
- **Conferido em todos os shaders:** cada um dos 26 mil shaders do jogo é rodado antes e depois dos passes pelo oráculo de shaders.
- **Agora é sixmoon 5:** o atalho troca de nome sozinho; saves, configurações e a pasta de instalação ficam.

### Da 4.0

- **Mais fps com processador fraco:** com 6 núcleos, de 41 para 50 fps no nosso teste.
- **Menos travadas grandes:** shaders que o driver perdeu são vistos e refeitos antes de jogar.
- **Cheats refeitos:** teleporte que pousa no chão, armas, veículos, personagem, roupas, forma do corpo, mundo e câmera.
- **Progresso de todos:** o ranking mostra até onde cada jogador chegou.
- **Saves** são gravados sem parar o jogo.

### Da 3.0

- **Visual novo:** a lua atrás de cada página, uma barra fina de ícones e a sua conta do Discord embaixo; o F1 e o F4 dentro do jogo no mesmo estilo.
- **Saves na nuvem:** entre com o Discord; cada save sobe sem travar o jogo e desce em outro PC. Dá pra desligar.
- **Partida ranqueada e ranking:** do zero ao fim no sixmoon, sem cheats nem mods, conferida pelo servidor. Três listas: mais conquistas, platina mais rápido e speedrun.
- **Loja de mods:** mods da comunidade, conferidos pela equipe, instalados com um clique (só o arquivo exato que foi conferido).
- **Cheats só no F4**, com três avisos antes de ligar.

### Números

Mesmo save, RTX 5090 + Ryzen 9 9950X3D, só NVIDIA:

|  | sixmoon 1.3 | sixmoon 7.9 | sixmoon 8 |
|---|---|---|---|
| 1440p, DLSS Qualidade, sem geração de quadros | 34 fps | 48–55 fps | **66–72 fps** |
| RAM do jogo | 27 GB | ~8,5 GB | ~9,5 GB |
| memória da placa | | 7,7 GB | **7,0 GB** |
| carregar até a cidade | | 55 s | **32 s** |

### Como instalar

1. Baixe o `sixmoon-setup.exe` nas [versões](https://github.com/srmooon/sixmoon7/releases/latest) e abra.
2. Ele baixa o sixmoon mais novo e instala, com o atalho "sixmoon 8" no menu Iniciar (e na área de trabalho, se você quiser). Vindo do sixmoon 7? A partir da 7.9.1 o launcher oferece **MIGRAR PARA O SIXMOON 8**; saves, ajustes e teclas ficam.
3. Abra o sixmoon 8, escolha a sua cópia do jogo em **Início** e aperte **JOGAR**.

### O launcher, página por página

#### Início
Jogar, a partida ranqueada e o que precisa de você agora: uma atualização, a configuração recomendada, a sua cópia do jogo.

![Início](shots/pt/home.png)

#### Ranking
O progresso de todos, mais conquistas, platina mais rápido e speedrun, com a sua posição. O top 3 de tempo precisa de vídeo conferido.

![Ranking](shots/pt/ranking.png)

#### Sua conta
Entrar com o Discord, a chave da nuvem, a sua partida ranqueada (começar, jogar, ver se ainda vale) e apagar a conta.

![Sua conta](shots/pt/account.png)

#### Mods
A loja (procurar, instalar, mandar o seu mod com o link do GitHub) e os mods instalados. Com um mod ligado, as conquistas ficam desligadas.

![Mods](shots/pt/mods.png)

#### Conquistas
O que você ganhou e o que falta, com uma barra e um filtro.

![Conquistas](shots/pt/achieve.png)

#### Ajustes
Os modos em cartões (Qualidade, Equilibrado, Desempenho, Desempenho máximo, Teste do Portwatch, Personalizado) e cada configuração por seção: Imagem, Luz, Na tela, Sistema, Controles. O mesmo que o menu F1.

![Ajustes](shots/pt/settings.png)

#### Controles
Mouse e teclado ou controle, as teclas, dirigir no teclado, sensibilidade do mouse e as opções do DualSense.

![Controles](shots/pt/controls.png)

#### Saves
Copiar o save, as pastas, cópia antes de cada abertura e voltar pra qualquer cópia guardada.

![Saves](shots/pt/saves.png)

#### Cheats
Já vêm com o sixmoon e ficam no F4 durante o jogo. Com os cheats ativados, as conquistas ficam desligadas.

![Cheats](shots/pt/cheats.png)

#### Mais
Controles, Requisitos, Ferramentas, Novidades, Discord e Sobre.

![Mais](shots/pt/more.png)

#### Ferramentas
Logs e enviar o log pro srmoon, a procura de atualizações, o idioma (Português, English, Español), instalar e atalhos.

![Ferramentas](shots/pt/tools.png)

#### Requisitos
O que o seu PC precisa, o que este PC tem e os downloads que o jogo usa.

![Requisitos](shots/pt/require.png)

### Requisitos

- Uma placa de vídeo com 6 GB de memória de vídeo ou mais: NVIDIA GeForce RTX 2060 ou mais nova, AMD Radeon RX 6600 ou mais nova, ou Intel Arc. Com menos, o launcher avisa, mas o jogo abre.
- Um processador de 6 núcleos (Ryzen 5 3600 / Core i5-10400). Mais fraco? Ligue a Economia de processador no F1.
- Windows 10/11, 64 bits.
- Internet uma vez a cada 24 horas.
- 16 GB de RAM no mínimo, 32 GB recomendado.
- O seu próprio dump do jogo (não vem junto).

**Nome do processo:** `sixmoon.exe`

---

## Español

**sixmoon 8** es el proyecto de **srmoon** que ejecuta juegos de Xbox Series en PC, desde tu propio dump. Es la mayor actualización de la historia de sixmoon: el motor nuevo, el **Motor Sixmoon**, prepara en tu PC una versión del juego hecha para PC, con más fps, menos memoria y carga más rápida. Encima, la nube, un ranking, una tienda de mods, 62 minijuegos y el launcher.

- **Descarga:** `sixmoon-setup.exe` en las [versiones (Releases)](https://github.com/srmooon/sixmoon7/releases/latest) de este repositorio. Es solo el instalador: descarga el sixmoon más nuevo de las versiones del propio proyecto en https://git.sixmoon.org/SrMoon/sixmoon8/releases y lo instala.
- **Sitio:** https://sixmoon.org (requisitos, "¿Mi PC lo corre?" y el ranking en vivo)
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): reporta errores, pide ayuda, sigue las novedades y habla directo con srmoon.

### Qué hay de nuevo en 8.0

- **Motor Sixmoon, un motor nuevo:** prepara en tu PC una versión del juego hecha para PC, que dibuja cada cuadro directo en la tarjeta. En nuestro PC de prueba, misma escena y mismos gráficos: 7.9 hacía 48 a 55 fps, 8.0 hace 66 a 72; la carga hasta la ciudad bajó de 55 a 32 segundos. Si no abre en tu PC, sixmoon abre solo con el motor de 7.9.
- **Todo empieza en el mínimo de memoria y procesador**, y la pestaña nueva **F1 > Rendimiento** muestra en vivo lo que usa el juego y deja subirlo, con ahorro de procesador para procesadores débiles.
- **Benchmark honesto:** al aplicarlo, la Luz y la pestaña Rendimiento vuelven a lo normal, como en la prueba, para que los fps del juego sean los medidos.
- **12 minijuegos nuevos en 3D con música** (62 en total), una pantalla de carga nueva con música y barra de progreso, y decenas de arreglos de cierres.
- **Tarjetas AMD:** un motor nuevo propio en Windows, para RX 6000, 7000 y 9000.
- **Internet una vez cada 24 horas:** al pulsar JUGAR, sixmoon comprueba una clave en su servidor; sin internet abre hasta 24 horas desde la última vez que se conectó.
- Los shaders se preparan de nuevo una vez, para el motor nuevo. Partidas, ajustes y teclas se quedan.

### De 7.0

- **DLSS 5 (experimental):** la IA de NVIDIA rehace la luz y el detalle de la imagen terminada. Desactivado por defecto; tarjetas RTX, driver 616.56 o más nuevo. NVIDIA solo lo admite en RTX 50: en RTX 20 a 40 corre con un archivo modificado por la comunidad. Probado solo en una RTX 5090.
- **Imagen más nítida:** suelo, paredes y ropa más nítidos con DLSS, y un filtro de imagen suave. Los dos se apagan en F1.
- **Tres Benchmarks:** FPS, Belleza y DLSS 5, y se puede usar cualquier configuración probada.
- **Verificar la integridad de los archivos:** encuentra el archivo de tu copia que falta o está dañado.
- **Chat del directo en el juego:** Twitch, Kick y YouTube juntos.
- **El launcher abre mejor:** pantalla de apertura, menos espera, una sola ventana, botón para ocultarlo junto al reloj y botón de volumen.
- **Ahora es sixmoon 7:** el acceso directo cambia de nombre solo; partidas, ajustes y la carpeta de instalación se quedan. Los shaders se preparan de nuevo una vez.

### De la 6.1

- **NVIDIA, AMD e Intel, cada una con su versión:** el instalador y la actualización traen las tres, y el launcher abre sola la de tu tarjeta (la etiqueta junto al 7: NVIDIA verde, AMD roja, Intel azul), con botones para cambiar. Partidas, ajustes y logros son los mismos.
  - **NVIDIA:** DLSS, generación de cuadros hasta 6x, Reflex.
  - **AMD (en prueba):** Radeon RX 6000 o más nueva, FSR 4 / FSR 3.1 con generación de cuadros 2x, y arreglos para Radeon.
  - **Intel (en prueba):** Intel Arc, XeSS, generación de cuadros de XeSS hasta 4x, XeLL.
  - Las versiones AMD e Intel aún no se probaron en esas tarjetas: si tienes una, juega y usa **Enviar log**.
- **Un tutorial en el launcher:** burbujas que muestran cada parte, con Siguiente, Volver y Saltar.

### De la 6.0

- **Minijuegos mientras se preparan los shaders:** seis juegos y un quiz de 71 preguntas en la ventana de preparación; el juego se abre solo al final. Idea de sixmoon: no conocemos otro port que lo tenga.
- **Menos cierres por memoria:** la memoria del juego se usa poco a poco, y ya no se cierra con el archivo de paginación pequeño o desactivado. El launcher avisa con menos de 16 GB de RAM.
- **Ahora es sixmoon 6:** el acceso directo cambia de nombre solo; partidas, ajustes y la carpeta de instalación se quedan.

### De 5.0

- **Shaders más rápidos:** nuevos pases de limpieza en el traductor de shaders, traídos por **MrKitanoX**. En una RTX 5060 Ti (perfil Series S, 1080p, DLSS Calidad), de 31-33 a 37-39 fps.
- **Comprobado en todos los shaders:** cada uno de los 26 mil shaders del juego se ejecuta antes y después de los pases con el oráculo de shaders.
- **Ahora es sixmoon 5:** el acceso directo cambia de nombre solo; partidas, ajustes y la carpeta de instalación se quedan.

### De la 4.0

- **Más fps con un procesador débil:** con 6 núcleos, de 41 a 50 fps en nuestra prueba.
- **Menos tirones grandes:** los shaders que el driver perdió se encuentran y se rehacen antes de jugar.
- **Trucos rehechos:** teletransporte que aterriza en el suelo, armas, vehículos, personaje, ropa, forma del cuerpo, mundo y cámara.
- **Progreso de todos:** el ranking muestra hasta dónde llegó cada jugador.
- **Las partidas** se guardan sin parar el juego.

### De la 3.0

- **Aspecto nuevo:** la luna detrás de cada página, una barra fina de iconos y tu cuenta de Discord abajo; el F1 y el F4 del juego con el mismo estilo.
- **Partidas en la nube:** entra con Discord; cada partida sube sin trabar el juego y baja en otro PC. Se puede apagar.
- **Partida clasificatoria y ranking:** de cero al final en sixmoon, sin trucos ni mods, verificada por el servidor. Tres listas: más logros, platino más rápido y speedrun.
- **Tienda de mods:** mods de la comunidad, revisados por el equipo, instalados con un clic (solo el archivo exacto que se revisó).
- **Trucos solo en F4**, con tres avisos antes de activarlos.

### Números

Misma partida, RTX 5090 + Ryzen 9 9950X3D, solo NVIDIA:

|  | sixmoon 1.3 | sixmoon 7.9 | sixmoon 8 |
|---|---|---|---|
| 1440p, DLSS Calidad, sin generación de fotogramas | 34 fps | 48–55 fps | **66–72 fps** |
| RAM del juego | 27 GB | ~8,5 GB | ~9,5 GB |
| memoria de la tarjeta | | 7,7 GB | **7,0 GB** |
| carga hasta la ciudad | | 55 s | **32 s** |

### Cómo instalar

1. Descarga `sixmoon-setup.exe` de las [versiones](https://github.com/srmooon/sixmoon7/releases/latest) y ábrelo.
2. Descarga el sixmoon más nuevo y lo instala, con el acceso directo "sixmoon 8" en el menú Inicio (y en el escritorio si quieres). ¿Vienes de sixmoon 7? Desde 7.9.1 su launcher ofrece **MIGRAR A SIXMOON 8**; partidas, ajustes y teclas se quedan.
3. Abre sixmoon 8, elige tu copia del juego en **Inicio** y pulsa **JUGAR**.

### El launcher, página por página

#### Inicio
Jugar, la partida clasificatoria y lo que te necesita ahora: una actualización, los ajustes recomendados, tu copia del juego.

![Inicio](shots/es/home.png)

#### Ranking
El progreso de todos, más logros, platino más rápido y speedrun, con tu puesto. El top 3 por tiempo necesita un video revisado.

![Ranking](shots/es/ranking.png)

#### Tu cuenta
Entrar con Discord, el interruptor de la nube, tu partida clasificatoria (empezarla, jugarla, ver si sigue contando) y borrar tu cuenta.

![Tu cuenta](shots/es/account.png)

#### Mods
La tienda (buscar, instalar, enviar tu mod con su enlace de GitHub) y los mods instalados. Con un mod activado, los logros quedan desactivados.

![Mods](shots/es/mods.png)

#### Logros
Lo que ganaste y lo que falta, con una barra y un filtro.

![Logros](shots/es/achieve.png)

#### Ajustes
Los modos en tarjetas (Calidad, Equilibrado, Rendimiento, Rendimiento máximo, Prueba de Portwatch, Personalizado) y cada ajuste por sección: Imagen, Luz, En pantalla, Sistema, Controles. Lo mismo que el menú F1.

![Ajustes](shots/es/settings.png)

#### Controles
Ratón y teclado o mando, las teclas, conducir con el teclado, sensibilidad del ratón y las opciones del DualSense.

![Controles](shots/es/controls.png)

#### Partidas
Copiar la partida, las carpetas, una copia antes de cada inicio y volver a cualquier copia guardada.

![Partidas](shots/es/saves.png)

#### Trucos
Vienen con sixmoon y están en F4 mientras juegas. Con los trucos activados, los logros quedan desactivados.

![Trucos](shots/es/cheats.png)

#### Más
Controles, Requisitos, Herramientas, Novedades, Discord y Acerca de.

![Más](shots/es/more.png)

#### Herramientas
Logs y enviar el log a srmoon, la búsqueda de actualizaciones, el idioma (Português, English, Español), instalar y accesos directos.

![Herramientas](shots/es/tools.png)

#### Requisitos
Lo que tu PC necesita, lo que tiene este PC y las descargas que usa el juego.

![Requisitos](shots/es/require.png)

### Requisitos

- Una tarjeta gráfica con 6 GB de memoria de vídeo o más: NVIDIA GeForce RTX 2060 o más nueva, AMD Radeon RX 6600 o más nueva, o Intel Arc. Con menos, el launcher avisa, pero el juego abre.
- Un procesador de 6 núcleos (Ryzen 5 3600 / Core i5-10400). ¿Más débil? Activa el Ahorro de procesador en F1.
- Windows 10/11, 64 bits.
- Internet una vez cada 24 horas.
- 16 GB de RAM como mínimo, 32 GB recomendado.
- Tu propio dump del juego (no incluido).

**Nombre del proceso:** `sixmoon.exe`
