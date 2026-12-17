# Guia Completo de Traduções e Dublagens PT-BR para Ports de PC

> **Navegação:** [Catálogo Principal](../README.md) · [Catálogo Web](../index.html)

Este guia reúne o passo a passo exato e os links de onde baixar e instalar as **traduções e dublagens em Português Brasileiro (PT-BR)** para os ports nativos de console, recompilações estáticas (`PS2Recomp`, `XenonRecomp`, `ReXGlue`, `N64Recomp`, `libultraship`, `DolRecomp`) e source ports listados neste repositório.

---

## Legenda dos 4 Tipos de Suporte a PT-BR

1. `Nativo PT-BR` **PT-BR Nativo / Oficial no Port:** O próprio executável do port ou a mídia original (como os discos brasileiros de PS4 e Xbox 360) já vem com Português Brasileiro integrado (basta escolher `Português (Brasil)` nas configurações).
2. `Mod PT-BR` **Mod Direto no Port (`.otr`, `.o2r`, `.nrm`, Mod Manager):** A tradução é um arquivo leve que você coloca na pasta `mods/` do port (ou ativa no Mod Manager próprio) **sem precisar alterar sua ROM/ISO original**.
3. `Patch PT-BR` **Patch na ROM / ISO (`.bps`, `.xdelta`, `.ips`, `.pak`):** Você aplica a tradução na ROM/ISO (ou substitui os arquivos `.PAK`/`.WAD`) antes de o port extrair os assets.
4. `Inglês / Arcade` **Sem Tradução Conhecida / Textos Mínimos:** Jogos de corrida/luta arcade com pouquíssimo texto ou projetos recentes cuja tradução ainda está em andamento.

---

## 1. Jogos com PT-BR 100% Nativo (Zero Configuração Extra!)

Estes projetos já trazem **Português Brasileiro** (muitos inclusive com **Dublagem Oficial Brasileira!**) direto de fábrica:

| Jogo / Projeto | O que está em PT-BR? | Como ativar |
| :--- | :--- | :--- |
| **God of War III Remastered (`GOW3rehooked` / `SpartanPort`)** | `Dublado PT-BR` **Dublagem Oficial Brasileira + Legendas e Menus PT-BR** | Use o dump da edição brasileira/latina (`CUSA01623`). O idioma já inicia em PT-BR nativamente! |
| **Shadow of the Colossus Remake (`ShadowOfTheColossus-PC`)** | Legendas PT-BR **Legendas e Menus Oficiais em PT-BR** | Já incluso nativamente nos arquivos do Remake (`CUSA08809`). |
| **Bloodborne (`bloodborne_pc` / `LanternEngine`)** | `Dublado PT-BR` **Dublagem Oficial Brasileira + Legendas e Menus PT-BR** | Já incluso nativamente no dump de *Bloodborne GOTY* (`CUSA03173` / `CUSA00900`). |
| **MediEvil Remake (`medievil_2019_pc_port`)** | `Dublado PT-BR` **Dublagem Oficial Brasileira + Legendas PT-BR** | Já incluso nativamente nos arquivos do jogo. |
| **Forza Horizon 1 (`pinyon-shift` / `FH1-ReImagined`)** | `Dublado PT-BR` **Dublagem Oficial Brasileira + Legendas e Menus PT-BR** | Já incluso no disco original de Xbox 360. |
| **Gears of War: Judgment (`gears-judgement-recomp`)** | `Dublado PT-BR` **Dublagem Oficial Brasileira + Legendas PT-BR** | Já incluso no disco original de Xbox 360. |
| **Viva Piñata: Trouble in Paradise (`TiP-Recomp`)** | `Dublado PT-BR` **Dublagem Oficial Brasileira + Textos PT-BR** | Já incluso no disco original de Xbox 360. |
| **Jak and Daxter 1, Jak II e Jak 3 (`OpenGOAL`)** | Legendas PT-BR **Menus, Diálogos e Legendas 100% em PT-BR** | No menu de opções do jogo no **OpenGOAL**, mude o idioma de texto/legenda para **Português (Brasil)**. |
| **Silent Hill 2 (`Enhanced Edition`)** | Legendas PT-BR **Menus, Cartas, Enigmas e Legendas 100% em PT-BR** | Durante o instalador oficial (`SH2EE Setup`), marque o pacote de idioma **Brazilian Portuguese**. |
| **The Legend of Dragoon (`Severed Chains`)** | Legendas PT-BR **Tradução PT-BR Completa (+ Projeto de Dublagem)** | Parceria oficial com a equipe brasileira **Projeto Dragoon** (`projeto-dragoon.com.br`). |
| **Crash of the Titans (`MojoRecomp`, arquivado)** | Legendas PT-BR **Menus e Legendas 100% em PT-BR** | Criado pelo tradutor brasileiro **OAleex**, com a tradução PT-BR embutida. O projeto foi arquivado na release v1.1.0; o port ativo do catálogo é o `crashott-pc`. |
| **Diablo 1 + Hellfire (`DevilutionX`)** | Legendas PT-BR **100% em PT-BR** (+ pacote de dublagem PT-BR opcional) | Selecione `Português (Brasil)` em *Settings > Language*. |
| **AM2R (Another Metroid 2 Remake)** | Legendas PT-BR **Menus e Logs 100% em PT-BR** | Selecione `Português` nas opções de idioma do jogo. |
| **OpenRCT2 / OpenTTD / CorsixTH / fheroes2 / VCMI** | Legendas PT-BR **100% em PT-BR** | Selecione `Portuguese (Brazilian)` nas opções do launcher/jogo. |
| **Grim Fandango / Full Throttle / The Dig (`ScummVM`)** | `Dublado PT-BR` **Dublagem Clássica Oficial da Brasoft em PT-BR!** | Use os CDs brasileiros originais distribuídos pela Brasoft nos anos 90. |
| **Disney's Hercules (`hercules-recompiled`)** | `Dublado PT-BR` **Dublagem Clássica Oficial da Disney em PT-BR!** | Use a imagem de disco do CD original brasileiro de Hércules. O port carrega o áudio em português dos dubladores do filme automaticamente! |
| **The Simpsons: Hit & Run (Donut Team / PC)** | `Dublado PT-BR` **Dublagem dos Simpsons em PT-BR + Textos** | Baixe o pacote de dublagem brasileira e ative no **Lucas' Simpsons Hit & Run Mod Launcher**. |
| **International Superstar Soccer Deluxe (`issd-native`)** | `Dublado PT-BR` **Narração Brasileira Clássica (Ronaldinho 97!)** | Roda nativamente com a ROM modificada do Campeonato Brasileiro / Ronaldinho 97! |
| **The Last of Us Remastered (`tlou-remastered-pc`)** | `Dublado PT-BR` **Dublagem Oficial Brasileira + Legendas** | Use o dump da versão americana/brasileira de PS4. |
| **inFAMOUS First Light (`infamous-first-light-pc`)** | `Dublado PT-BR` **Dublagem e Textos Oficiais em PT-BR** | Use o dump da versão americana/brasileira de PS4. |
| **Mortal Kombat Komplete Edition (`mk9-lauta`)** | Legendas PT-BR **Legendas e Menus Oficiais (áudio em inglês)** | Presente no lançamento brasileiro de Xbox 360; algumas cópias europeias podem não ter PT-BR. |
| **Soul Sacrifice Delta (`ss-delta`)** | Legendas PT-BR **Textos e Legendas Oficiais** | Use o dump americano (`PCSA00152`); a versão europeia não tem português. |
| **Orbitals (`OrbitalsPCRecomp`)** | `Dublado PT-BR` **Dublagem e Textos Oficiais em PT-BR** | Oficial no jogo de Switch 2; escolha *Portuguese* nas configurações do port (ou `language=17` no `.ini`). |
| **Yoshi and the Mysterious Book (`YATMB`)** | Legendas PT-BR **Textos Oficiais em PT-BR** | Segue o idioma do sistema ou use `lang = pt-BR` na seção `[language]` do `yatmb.ini`. |
| **Donkey Kong Country Returns HD (`Unbarreled`)** | Legendas PT-BR **Textos Oficiais (update 1.1.0)** | Use os arquivos `exefs`/`romfs` da versão 1.1.0 e escolha *Português (Brasil)* no port; com a 1.0.0 o texto fica em inglês. |
| **Diablo III: Reaper of Souls UEE (`SanctuaryPort`)** | `Dublado PT-BR` **Dublagem e Textos Oficiais em PT-BR** | Use o dump brasileiro de PS4 (`CUSA00243`); o americano (`CUSA00242`) não tem português. |
| **Xenogears (`xenogears-ex-machina`)** | Legendas PT-BR **Texto em PT-BR embutido no port** | Troque o idioma nas opções do port a qualquer momento; não precisa de ISO traduzida. |
| **Midnight Club 3: DUB Edition Remix (`mc3port`)** | Legendas PT-BR **Tradução de fã (refresh) integrada** | Escolha *Português (Brasil)* em *Game language*; o port gera os arquivos traduzidos a partir do seu disco. |

---

## 2. Como Instalar Mods PT-BR nos Ports de N64, Xbox 360 e GameCube/Wii U

### A. Ship of Harkinian (Ocarina of Time) & 2Ship2Harkinian (Majora's Mask)
1. Gere o seu arquivo base normalmente com uma ROM original (**sem patch**) do jogo.
2. Baixe o pacote de tradução PT-BR no **GameBanana**:
   * **Ocarina of Time (SoH):** [Tradução PT-BR `.otr` / `.o2r`](https://gamebanana.com/mods/473895)
   * **Majora's Mask (2S2H):** [Tradução PT-BR `.o2r`](https://gamebanana.com/mods/542278)
3. Coloque o arquivo `.otr` ou `.o2r` baixado dentro da pasta `mods/` (localizada junto ao executável do port).
4. Abra o jogo, pressione `Esc` (ou `F1`) para abrir a barra superior -> *Settings* -> **Languages** e ative a opção do mod PT-BR (ou reinicie o jogo com o mod ativo).

### B. Zelda64: Recompiled & Banjo: Recompiled (`N64Recomp`)
Os projetos baseados no `N64Recomp` suportam mods nativos no formato **`.nrm`** (basta arrastar e soltar na tela de Mods do jogo!):
* **Zelda64: Recompiled (Majora's Mask):** Baixe o [Mod `.nrm` PT-BR no GameBanana (#678789)](https://gamebanana.com/mods/678789) e clique em **Mods -> Install Mod** no menu inicial.
* **Banjo: Recompiled (Banjo-Kazooie):** Baixe o [Mod `.nrm` PT-BR no GameBanana (#678790)](https://gamebanana.com/mods/678790) e instale pelo menu **Mods** do jogo.

### C. Xbox 360 Recomps (`UnleashedRecomp`, `re:Blue`, `LostOdysseyRecomp`, `Fable2Recomp`, `DownpourRecomp`)
* **Sonic Unleashed (`UnleashedRecomp`):** Use o **HedgeModManager** para instalar o mod **Sonic Braleashed (Tradução PT-BR)** e a **Dublagem Projeto Lobão** disponíveis na seção [Sonic Unleashed do GameBanana](https://gamebanana.com/games/6475).
* **Blue Dragon (`re:Blue`):** Compatível com a tradução 100% PT-BR feita por **LeandroCiC** (disponível no *Romhacking.net.br* e *João13 Traduções*).
* **Lost Odyssey (`LostOdysseyRecomp`):** Possui pacote completo de tradução PT-BR (incluindo os contos "Mil Anos de Sonhos" e dublagem IA opcional) feito especificamente para o *LostOdysseyRecomp*.
* **Fable II (`Fable-2-Recomp`):** Compatível com a localização PT-BR da edição GOTY liderada por **Dio Carvalho** (GitHub / Romhacking.net.br).
* **Silent Hill: Downpour (`DownpourRecomp`), Dante's Inferno (`hells-gate-recomp`) & Condemned 2 (`Condemned2Recomp`):** Compatíveis com as traduções de Xbox 360 disponíveis na **Tribo Gamer** e **João13 Traduções**.

### D. GameCube & Wii U Ports (`ZeldaWWHDRecomp`, `Dusklight`, `Nebula`, `sms-pc-port`)
* **The Wind Waker HD (`ZeldaWWHDRecomp` / `SwitchWakerHD`):** Baixe a tradução PT-BR de Wii U da equipe **Triforce Heroes Traduções** e aplique na pasta `content/` do seu dump do Wii U.
* **Twilight Princess (`Dusklight`):** Compatível com pacotes de localização e com a tradução PT-BR de GameCube (Central de Traduções / Tribo Gamer).
* **Super Mario Galaxy (`Nebula`) & Mario Kart Wii (`WiiCompiled`):** Compatíveis com as traduções PT-BR de Wii dos grupos *Brazilian Warriors / Nintendo BR* e *Guilherme Dias* (*João13 Traduções*).
* **Super Mario Sunshine (`sms-pc-port`):** Compatível com a tradução PT-BR de GameCube (geralmente selecionando o idioma Espanhol nas opções do jogo após aplicar o patch).

### E. Super Smash Bros. Ultimate no PC (`OpenSmash-Ultimate`)
* **Tradução Completa de Menus e Regras:** Baixe o mod [**SSBU Traduzido pra PT-BR** no GameBanana (#402324)](https://gamebanana.com/mods/402324). Esse mod substitui as mensagens do sistema, nomes de golpes, regras de torneio, espíritos e modo aventura para o Português do Brasil.
* **Dublagem Oficial do Narrador e Personagens:** Baixe o mod [**Brazilian Dub (Dublagem PT-BR)** no GameBanana (#58580)](https://gamebanana.com/sounds/58580). Ele insere os áudios e anúncios do Narrador em português ao selecionar lutadores e nas telas de vitória!
* **Como Instalar no PC:**
  1. No launcher do `OpenSmash-Ultimate`, abra a aba **Mods** e instale os dois `.zip` baixados do GameBanana (o runtime já inclui o ARCropolis). O jogo precisa estar no update 13.0.5.
  2. Ao iniciar o jogo, ele carregará os assets em PT-BR automaticamente!
* **Outros jogos da franquia Smash:**
  * **Super Smash Bros. Melee (`melee-pc` / `Melee Unlocked`):** Compatível com patches PT-BR aplicados na ISO `GALE01` de GameCube e pacotes de texturas personalizadas.
  * **Super Smash Bros. 64 (`BattleShip` / `smash64r`):** Aplique o patch de tradução PT-BR na ROM de Nintendo 64 (via FURT / Romhacking.net.br) antes de extrair os assets.

---

### F. Pokémon Sword & Shield Recomp (`SwShRecomp`)
* Baixe ou extraia o mod de tradução PT-BR (formato RomFS / LayeredFS).
* Coloque a pasta do mod dentro do diretório do jogo em: `mods/Traducao PT-BR/romfs/`.
* No arquivo `larecomp.ini` (ou pelo menu F12 dentro do jogo), defina:
  ```ini
  fps = 60
  mod = Traducao PT-BR
  ```
* O recompiler carrega automaticamente os arquivos traduzidos de diálogos, itens e menus da pasta `romfs` e executa o jogo liso a 60 FPS com anti-aliasing e FSR.

### G. Kirby and the Forgotten Land Recompiled (`ForgottenLandRecomp`)
* O projeto `scarxity/kirby-forgotten-land-recompiled` (construído sobre a engine do LAS Recomp) suporta nativamente mods no formato LayeredFS (`mods/<nome>/romfs/...`).
* Extraia o mod de tradução PT-BR da **PKG Traduções** (e opcionalmente o mod de 60 FPS) dentro da pasta `mods/` do diretório do jogo (ex.: `mods/Traducao PT-BR/romfs/`).
* Abra o `ForgottenLandLauncher.exe`, acesse a aba **Settings** para ativar os mods e definir a ordem de prioridade, e clique em **Play**.

### H. Novos Ports com Tradução PT-BR de Fãs (dezembro de 2026)
* **Pokémon Legends: Z-A (`PokeZ-ARecomp`):** tradução da [Steins;Traduções v0.3.0](https://joao13traducoes.com/2025/10/ns-pokemon-legends-z-a-steins-traducoes/) (textos 100%, gráficos cerca de 90%), para o jogo com a atualização 2.0.1.
* **Pokémon Brilliant Diamond (`strahlender-xnu`):** tradução completa de [Doug-metria](https://github.com/Doug-metria/pokemon-bdsp-traducao-ptbr), feita para o port de PC de BDSP em Unity; compatibilidade com o Strahlender não confirmada.
* **Gears of War 2 (`gears-of-war-2-pc-port`):** tradução da SpeedVash Traduções (v13A) e o projeto [Gears2-PTBR](https://github.com/Gears2-PTBR/Gears2-PTBR), feito para o COGBox (GitLab), com vozes geradas por IA.
* **TimeSplitters: Future Perfect (`timesplitters-future-perfect-pc`):** [tradução de LoTSant](https://www.romhacking.net.br/index.php?topic=3265.0) (textos 94%), adaptada para este port no GameBanana (mod 741842).
* **Monster Hunter Portable 3rd HD (`Yakumo`):** [patch de fãs rafsiq v1.1](https://github.com/rafsiq/monster-hunter-portable-3rd-ptbr), aplicado sobre a tradução inglesa da Team Maverick One.
* **Xenoblade Chronicles DE (`Monado-Reborn`):** tradução de fãs Mafra v0.6.0a, com o epílogo Future Connected.
* **Super Mario Sunshine (`sms-launcher`):** o próprio launcher oferece *Português (Brasil)* com a tradução de fãs da TraducoesPKG (parcial).
* **Castlevania: Dawn of Sorrow (`cdos-nintendods-recomp`):** o port aceita, com autorização, a [tradução v1.1 de Solid One e equipe](https://github.com/leomontenegro6/cdos-traducao-ptbr/releases), importada em *F1 > Mods*.
* **Banjo-Tooie Recompiled:** prévia v0.2.4 da [tradução de Ricecgames](https://github.com/ricecgames/banjo-tooie-recompiled-ptbr/releases) como mod `.nrm`, usada com a ROM USA original.
* **Paper Mario: The Origami King (`origamirecomp`) e Tokyo Mirage Sessions #FE Encore (`TMSRecomp`):** traduções de fãs da Traduções PKG em formato RomFS, para o menu de mods dos ports; compatibilidade com a versão exigida por cada port não confirmada.
* **Patches de ISO ainda não testados nos ports novos:** GTA San Andreas PS2 (Eleiam/Tribo Gamer), Rule of Rose (Os Aristocratas do Giz Vermelho), Persona 4 (Daniel Pereira, Marcelo Gouvêa e equipe), GTA IV de Xbox 360 (GameVicio, Alex666 e Spektroos), Valkyrie Profile 2 (trulio2 e SpeedVash), Gran Turismo 1 (Heero-Yui, parcial) e Xenogears no Weltall (jdomingos). Os ports conferem o executável original, então a imagem traduzida pode ser recusada.
* **Atenção ao português de Portugal:** *WipEout Omega Collection*, *Sly 2 & 3*, *Resistance 2*, *MotorStorm: Pacific Rift* e *Luigi's Mansion 2 HD* só têm PT-PT oficial, não PT-BR.

## 3. Como Usar ISOs e ROMs Traduzidas no PS2, PS1 e SNES

### A. Recompilações de PS2 (`PS2Recomp`) — *God of War 1 & 2, Shadow of the Colossus, Urban Reign, Burnout 3*
Como os projetos baseados em `PS2Recomp` traduzem o executável principal (`SCUS`/`SLUS`) para C++ nativo, mas **carregam os arquivos de dados (`.PAK`, `.WAD`, `.DAT`, `.STR`) diretamente da ISO**:
* **God of War 1 (`gow-native-pc`, ISO de PS2):** Você pode usar a ISO com a **Tradução PT-BR v4.4 do OAleex Traduções** ou a **Dublagem PT-BR da STR Brasil**. O **GOWC-PC** (`Supermedo/gowc-pc`, God of War 1 e 2 da coletânea de PS3) usa o disco americano de PS3, e esses patches de PS2 não se aplicam a ele.
* **Burnout 3 (`Takedawn` / `burnout3-pc`), Urban Reign (`urban-reign-recomp`), Castlevania: Curse of Darkness (`noble-archimedes`) e Resident Evil Code: Veronica X (`recvx-enhanced-port`):** Compatíveis com as ISOs traduzidas em PT-BR disponíveis no *João13 Traduções*, *Romhacking.net.br* e *Central de Traduções*.

### B. Recompilações e Ports de PS1 (`PSXRecomp`, `SymphonyRecomp`, `REDRIVER2`, `Classic REbirth`)
* **Castlevania: Symphony of the Night (`SymphonyRecomp`):** Aceita a imagem `.bin/.cue` americana (`SLUS-00067`) com as clássicas traduções e dublagens PT-BR aplicadas!
* **Driver 2 (`REDRIVER2`) & Legacy of Kain: Soul Reaver (`soul-reaver-recomp`):** Aceitam os CDs com as lendárias **Dublagens Brasileiras de PS1**!
* **Resident Evil 1, 2, 3 & Dino Crisis 1, 2 (`Classic REbirth` / `Project-RE-Visited-RE3`):** Possuem pacotes completos de legendas PT-BR e dublagens brasileiras.

### C. Ports Nativos de SNES (`zelda3`, `smw`, `snesrecomp`)
* **Zelda: A Link to the Past (`snesrev/zelda3`):** Ao rodar o extrator de assets, você pode passar uma ROM já traduzida em PT-BR ou configurar o `zelda3.ini` para carregar o pacote de diálogos traduzidos!
* **Super Mario World (`snesrev/smw`), Super Metroid (`SuperMetroidRecomp`), DKC 1/2/3 (`DKCRecomp`) e International Superstar Soccer Deluxe (`issd-native`):** Compatíveis com patches de tradução PT-BR na ROM.

---

## Onde Encontrar Traduções e Dublagens Confiáveis no Brasil
* [**GameBanana**](https://gamebanana.com/) — Principal hub de mods `.otr`, `.o2r` e `.nrm` para ports de N64, Xbox 360 e Sonic.
* [**Fórum Unificado de Romhacking e Tradução (FURT / Romhacking.net.br)**](https://www.romhacking.net.br/) — Maior arquivo histórico de patches `.ips`, `.bps` e `.xdelta` para ROMs e ISOs no Brasil.
* [**Central de Traduções**](https://www.centraldetraducoes.net.br/) & [**Tribo Gamer**](https://tribogamer.com/traducoes/) — Principais portais para traduções de PC, PS2, PS3, Xbox 360 e GameCube.
* [**OAleex Traduções** (perfil no GitHub)](https://github.com/OAleex) — Referência em traduções de *God of War 1 & 2*, *Crash* e criador do *MojoRecomp* e do *OpenShao*. O antigo blog do OAleex saiu do ar.
