# Guia: Descompilações e Ports Nativos de Console (PS1, PS2, N64, SNES, GBC, GC)

> **Navegação:** [Catálogo Principal](../README.md) · [Catálogo Web](../index.html) · [Guia PT-BR](guia-traducoes-ptbr.md)

Estes projetos são frutos de engenharia reversa completa (descompilação manual do código de máquina original para C, C++ ou GOAL), gerando executáveis nativos de PC com desempenho superior a qualquer emulador.

---

## Tabela Completa de Descompilações e Ports Nativos

| Projeto | Jogo Original | Plataforma Base | Sistemas | Status PT-BR | Como ter PT-BR / Onde Baixar |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[OpenGOAL (`jak-project`)](https://opengoal.dev/)** | *Jak & Daxter: The Precursor Legacy*, *Jak II* e *Jak 3* | PlayStation 2 | Windows, Linux, macOS | `Nativo PT-BR` **100% Nativo no Port!** | Já vem embutido oficialmente no OpenGOAL! Basta escolher **Português (Brasil)** nas opções do jogo. |
| **[sm64coopdx](https://github.com/coop-deluxe/sm64coopdx/releases)** / **[Render96ex](https://github.com/Render96/Render96ex)** | *Super Mario 64* | Nintendo 64 | Windows, Linux, macOS, Android | `Patch PT-BR` **Mod de Texto e Dublagem PT-BR** | [Localização Brasileira SM64COOPDX (GameBanana)](https://gamebanana.com/mods/505265) + Mods de Dublagem PT-BR |
| **[TRX (`Tomb1Main` / `Tomb2Main`)](https://github.com/LostArtefacts/TRX/releases)** / **[OpenLara](https://github.com/XProger/OpenLara)** | *Tomb Raider I, II e III* | PS1 / PC | Windows, Linux, macOS | `Mod / Patch PT-BR` **Compatível com Tradução/Dublagem PC** | Substitua os arquivos de texto/áudio na pasta `data/` e `audio/` pelas traduções clássicas de PC |
| **[Severed Chains](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains/releases)** | *The Legend of Dragoon* (4 Discos) | PlayStation 1 | Windows, Linux, macOS | `Patch PT-BR` **Mod em adaptação (Projeto Dragoon)** | Motor suporta scripts traduzidos sem limite de ponteiros do PS1 ([Site Oficial](https://legendofdragoon.org/projects/severed-chains/)) |
| **[REDRIVER2](https://github.com/OpenDriver2/REDRIVER2/releases)** | *Driver 2* (2 Discos) | PlayStation 1 | Windows, Linux | `Mod / Patch PT-BR` **Compatível com arquivos PT-BR da ISO** | Extrai tabelas de texto e áudio das ISOs de PS1 |
| **[CTR-Native / CTR-ModSDK](https://github.com/CTR-tools/ctr-native)** | *Crash Team Racing* | PlayStation 1 | Windows, Linux | `Inglês / Arcade` **Requer ISO NTSC-U limpa** | Existem traduções/dublagens para a ISO de PS1, port nativo exige NTSC-U |
| **[WipEout Phantom Edition](https://github.com/wipeout-phantom-edition/wipeout-phantom-edition/releases)** | *WipEout (1995)* | PlayStation 1 | Windows, Linux, macOS | `Inglês / Arcade` **Não requer (Corrida Futurista)** | Requer arquivos `.bin`/`.cue` da versão PS1 USA |
| **[Perfect Dark PC Port](https://github.com/perfect-dark-pc-port/perfect_dark/releases)** | *Perfect Dark* | Nintendo 64 | Windows, Linux, macOS, Android | `Inglês / Arcade` **Sem PT-BR oficial no port** | Requer ROM `pd.ntsc-final.z64` (USA v1.1) na pasta `data/` |
| **[GoldenEye 007 PC Port](https://github.com/jkdansereau/goldeneye-pc-port)** | *GoldenEye 007* | Nintendo 64 | Windows, Linux, macOS | `Inglês / Arcade` **WIP (Decomp 100%)** | Baseado na descompilação `n64decomp/007` |
| **[Golden Balloon](https://github.com/akratch/goldenballoon)** | *Diddy Kong Racing* | Nintendo 64 | Windows, Linux, macOS, Web | `Inglês / Arcade` **Sem PT-BR no port** | Requer ROM USA v1.1 |
| **[Super Mario 64 DS PC (`tangOS`)](https://tangos.dev/)** | *Super Mario 64 DS* | Nintendo DS | Windows, Linux | `Inglês / Arcade` **Sem PT-BR no port** | Requer ROM USA `.nds` ([Repo mirror](https://github.com/tangosdev/sm64ds-decomp)) |
| **[Zelda 3 (`snesrev/zelda3`)](https://github.com/snesrev/zelda3)** | *The Legend of Zelda: A Link to the Past* | SNES | Windows, Linux, macOS, Switch, Android | `Patch PT-BR` **Script `dialogue.txt` / Assets PT-BR** | Gere o port com a ROM USA limpa e use o arquivo `dialogue.txt` / `zelda3_assets.dat` traduzido pela comunidade BR nas [Discussions](https://github.com/snesrev/zelda3/discussions) |
| **[Super Metroid (`snesrev/sm`)](https://github.com/snesrev/sm)** | *Super Metroid* | SNES | Windows, Linux, macOS | `Inglês / Arcade` **Não requer (Apenas intro)** | Requer ROM limpa `sm.smc` (USA/JP) |
| **[Super Mario World (`snesrev/smw`)](https://github.com/snesrev/smw)** | *Super Mario World* | SNES | Windows, Linux, macOS | `Inglês / Arcade` **Não requer** | Requer ROM limpa `smw.sfc` (USA) |
| **[Zelda: Link's Awakening DX Recomp](https://github.com/sp00nznet/LinksAwakening/releases)** | *Zelda: Link's Awakening DX* | Game Boy Color | Windows | `Patch PT-BR` **Compativel com ROM Traduzida** | Aplique patch PT-BR na ROM GBC antes de gerar o executável nativo |
| **[RSDKv5 (Sonic Mania Decomp)](https://github.com/RSDKModding/Sonic-Mania-Decompilation/releases)** | *Sonic Mania Plus* | PC / Consoles | Windows, Linux, macOS, Android, Switch | `Patch PT-BR` **Mod Completo PT-BR** | **Sonic Mania Plus - PT-BR Translation Mod** na pasta `mods/` ([GameBanana](https://gamebanana.com/games/6059)) |
| **[RSDKv4 (Sonic 1 Forever / Sonic 2 Absolute)](https://github.com/RSDKModding/RSDKv4-Decompilation/releases)** | *Sonic the Hedgehog 1 & 2 (2013)* | Mobile -> PC | Windows, Linux, Android | `Patch PT-BR` **Mod Completo PT-BR** | Requer `Data.rsdk` das versões mobile; mods PT-BR na pasta `mods/` |
| **[RSDKv3 (Sonic CD Restored)](https://github.com/RSDKModding/RSDKv3-Decompilation/releases)** | *Sonic CD (2011)* | Mobile/PC | Windows, Linux, Android | `Patch PT-BR` **Mod Completo PT-BR** | Requer `Data.rsdk`; suporta mods PT-BR na pasta `mods/` |
| **[Open Nectar (`projectPiki`)](https://github.com/projectPiki/pikmin)** | *Pikmin* | GameCube | Windows, Linux | `Inglês / Arcade` **WIP (Decomp 100%)** | Port nativo experimental a partir da ISO USA de GameCube |
| **[Dusk (`zeldaret/tp`)](https://github.com/zeldaret/tp)** | *Zelda: Twilight Princess* | GameCube | Windows, Linux | `Mod / Patch PT-BR` **Compatível com `.bmg` PT-BR de GC** | Decomp 100% concluída; port nativo lê os arquivos de mensagem `.bmg` extraídos da ISO |
| **[sms-launcher](https://github.com/chasem-dev/sms-launcher/releases)** | *Super Mario Sunshine* | GameCube | Windows, Linux, macOS | `Patch PT-BR` **Opção PT-BR no launcher** | Compila o port da descompilação a partir do seu disco `GMSE01`; tradução de fãs da TraducoesPKG (parcial). |
| **[paper-cut](https://github.com/LLCOOLT/paper-cut/releases)** | *Paper Mario: The Thousand-Year Door* | GameCube | Windows, Linux, macOS | `Patch PT-BR` **Tradução de fãs** | Constrói a descompilação de TTYD sobre a camada Aurora; [tradução SBraz Gamer](https://www.romhacking.net.br/index.php?topic=1459.0). |
| **[orre-launcher](https://github.com/chasem-dev/orre-launcher/releases)** | *Pokémon Colosseum* (e *XD*) | GameCube | Windows, Linux, macOS | `Inglês / Arcade` **Em inglês** | Compila o port a partir da descompilação pkmn-colosseum e do seu disco `GC6E01`. |
| **[lain-psx-decompiled](https://github.com/Y0oshi/lain-psx-decompiled/releases)** | *Serial Experiments Lain* | PlayStation 1 | Windows, Linux, macOS | `Inglês / Arcade` **Japonês** | Descompilação byte-matching com cliente nativo; PT-BR só existe no remake web de fãs. |
| **[pokeplatinum](https://github.com/cybervisi0n/pokeplatinum/releases)** | *Pokémon Platinum* | Nintendo DS | Windows, Linux | `Patch PT-BR` **Tradução de fãs E4T** | Port experimental baseado na descompilação pret; [tradução E4T v1.2.0](https://joao13traducoes.com/2021/11/nds-pokemon-platinum-version-e4t/) para a ROM USA. |
| **[OpenRAC](https://github.com/OpenRAC/OpenRAC/releases)** | *Ratchet & Clank* e *Ratchet & Clank: Going Commando* | PlayStation 2 | Windows, Linux, macOS | `Inglês / Arcade` **Sem PT-BR** | Descompilação matching instalada pelo launcher OpenRAC a partir do seu disco; não há tradução PT-BR conhecida. |
| **[Izanagi](https://github.com/Raikaru/Izanagi/releases)** | *Persona 4* | PlayStation 2 | Windows, Linux, macOS, Android | `Patch PT-BR` **Tradução de fãs (não testada no port)** | Port nativo sobre o Persona4-Decompilation; [tradução completa de fãs para a ISO USA](https://joao13traducoes.com/2018/12/ps2-persona-4-daniel-pereira-marcelo-gouvea-sora-phantasie-e-cia/). |
| **[cvs2-naomi-dc](https://github.com/gibletto/cvs2-naomi-dc/releases)** | *Capcom vs. SNK 2* | Arcade NAOMI / Dreamcast | Windows, Linux, 3DS, PSP, MiSTer | `Inglês / Arcade` **Pouco texto** | Descompilação 100% byte-matching; exige a imagem GD-ROM original. |
| **[namco22-decompile](https://github.com/spacestate1/namco22-decompile/releases)** | *Ridge Racer 2*, *Rave Racer*, *Time Crisis I e II*, *Cyber Sled* e outros | Arcade Namco System 22 | Windows, Linux | `Inglês / Arcade` **Pouco texto** | Descompilação em C com um executável nativo por jogo; usa seus ROM sets do MAME. |

---

## Destaques: Como Instalar e Ativar o PT-BR

### 1. OpenGOAL (*Jak & Daxter 1, Jak II e Jak 3*) — PT-BR 100% Nativo!
O **OpenGOAL** é um dos projetos mais impressionantes já feitos: a equipe recriou o compilador da linguagem *GOAL* (criada pelo fundador da Naughty Dog) para x86-64.
1. Baixe o **OpenGOAL Launcher** para Windows em [opengoal.dev](https://opengoal.dev/) (ou via nosso `Instalar-Ports.bat`).
2. Instale o Launcher, escolha *Jak and Daxter: The Precursor Legacy*, *Jak II* ou *Jak 3* e aponte para o seu arquivo `.iso` de PS2.
3. Depois que o OpenGOAL extrair e compilar o jogo (leva cerca de 1 a 2 minutos), **você pode apagar a `.iso` de PS2** para liberar vários GBs do seu disco `F:`!
4. **Como deixar em PT-BR:**
   - Não precisa baixar nada! Abra o jogo, vá em **Opções > Opções de Jogo > Idioma das Legendas / Idioma do Texto** e selecione **Português (Brasil)**.

### 2. Super Mario 64 (`sm64coopdx`) — Co-op Online + PT-BR + Dublagem
O **sm64coopdx** é o port nativo mais ativo e fácil de usar de *Super Mario 64* no Windows (funciona tanto single-player quanto co-op online para até 16 jogadores sem precisar abrir portas no roteador!).
1. Baixe o `sm64coopdx` para Windows em [coop-deluxe/sm64coopdx Releases](https://github.com/coop-deluxe/sm64coopdx/releases).
2. Ao abrir pela primeira vez, arraste sua ROM `Super Mario 64 (USA).z64` para a janela do jogo.
3. **Como deixar em PT-BR:**
   - Baixe a [Localização Brasileira para SM64COOPDX no GameBanana](https://gamebanana.com/mods/505265) e/ou mods de **Dublagem PT-BR**.
   - Coloque os arquivos na pasta `mods/` ou `lang/` dentro da pasta do `sm64coopdx` (ou em `%APPDATA%\sm64coopdx`).
