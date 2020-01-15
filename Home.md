![Logo](https://user-images.githubusercontent.com/13716824/29663135-b23ead6a-88c1-11e7-865c-1f7dd3b2efcf.png)


# TIC-80 tiny computer
### https://tic.computer

**TIC-80** é um pequeno computador que você pode utilizar para criar, jogar e compartilhar pequenos jogos. Você recebe ferramentas integradas para o desenvolvimento: editor de código, sprites, mapas, editores de som e um terminal de linha de comando, o que é suficiente para criar um mini jogo retrô. Uma vez que seu jogo esteja finalizad, você por exporta-loem um arquivo que será o cartucho, que pode ser armazenado e enviado para [o site do TIC-80](https://tic.computer/). Uma outra opção é empacotar em um player stand-alone que funcionará nas plataformas mais populares e pode ser distribuído como você bem entender. Para desenvolver um jogo no estilo retrô, todo o processo de criação e execução existem sob um série de limitações técnicas: [display](coordinate) de 240x136 pixel, [paleta](palette)de 16 cores, 256 sprites coloridos de 8x8 pixel, 4 canais de som, etc.

## Manual

1. [Especificação](#specification)
1. [Console](#console)
1. [Editor de Código](#code-editor)
1. [Editor de Sprite](#sprite-editor)
1. [Editor de Mapa](#map-editor)
1. [Editor de Efeitos Sonoros](#sfx-editor)
1. [Editor de Música](#music-editor)
1. [Atalhos](#hotkeys)
1. [Argumentos de Linha de Comando](#command-line-arguments)
1. [Plataformas Suportadas](#supported-platforms)
1. [Mods](#mods)
1. [Créditos](#credits)

## Especificações

    Tela             240x136 pixels, paleta de 16 cores
    Entrada          4 controles com 8 botões / mouse / teclado
    Sprites          256 sprites 8x8 frontais e 256 8x8 sprites para background
    Mapa             240x136 células, 1920x1088 pixels (240*8 x 136*8)
    Som              4 canais (com formatos de ondas editáveis)
    Código           64KB (ou 512KB utilizando os bancos [bankswitching] na versão PRO)
    Bankswitching    Até 8 bancos no cartucho (somente na versão PRO)

```
.-----------------------------------.
|    LAYOUT DA MEMÓRIA RAM de 80K   |
|-----------------------------------|
| ADDR  | INFO              | SIZE  |
|-------+---------------------+-------|
| 00000 | TELA                | 16320 | 240x136 = 32640 4bit pixels
| 03FC0 | PALETA              | 48    | 16 x 24bit valors de cor RGB
V 03FF0 | MAPA DA PALETA      | 8     | 16 x 4bit índices de cores (para troca de paleta para sprites individuais)
R 03FF8 | COR DE BORDA        | 1     | Valores de cor de 4bit
A 03FF9 | OFFSET DE TELA      | 2     | offset de tela horizontal/vertical [-128...+127]
M 03FFB | CURSOR DO MOUSE     | 1     | índice do cursor do mouse na lista de imagens frontais (cursor do sistema se 0)
| 03FFC | ...                 | 4     |
|-------+---------------------+-------|
| 04000 | SPRITES DE BG       | 8192  | 256 8x8 4bit sprites de background - #0 até #255
| 06000 | SPRITES DE FG(TILES)| 8192  | 256 8x8 4bit sprites frontais (tiles) - #256 até #511
| 08000 | MAPS                | 32640 | 8x8 240x136 células do mapa
| 0FF80 | CONTROLES           | 4     | State para 4 controles
| 0FF84 | MOUSE               | 4     | State do mouse X / Y / botões
| 0FF88 | TECLADO             | 4     | Status do teclado, código para 4 botões pressionados
| 0FF8C | ...                 | 16    |
| 0FF9C | REGISTROS DE SOM    | 72    | 18 bytes x 4 canais
| 0FFE4 | FORMAS DE ONDA      | 256   | 16 formas de onda, valores de 32 x 4bit cada
| 100E4 | SFX (EFEITOS SONOROS)| 4224  | 64 sons
| 11164 | PADRÕES DE MÚSICA   | 11520 | 64 linhas x 60 padrões
| 13E64 | TRILHAS MUSICAIS    | 408   | 8 trilhas
| 13FFC | MUSIC POS           | 4     | Condição atual da engine de música
| 14000 | ...                 | 0     |
'-------------------------------------'
```

[Especificação completa do layout da memória](RAM)

## Console

![Console Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/console.gif)

### Comandos disponíveis
* `help` - Exibe os comandos disponíveis
* `ram` - Exibe o layout dos 80K de [RAM](RAM)
* `exit` - Sair da aplicação
* `edit` - Exibe os editores
* `new [lua | moon | js | wren | fennel]` - Cria um novo cartucho _Hello World_
* `load <cartucho> [sprites | map | cover | code | sfx | music | palette]` - Carrega o cartucho <cartucho> a partir do sistema de arquivos local (você pode digitar o nome sem a extensão .tic), também é possível carregar apenas a seção de dados (sprites, mapa...) de outro cartucho
* `save <cartucho>` - Salva o cartucho <cartucho> nos arquivos locais, utilize as extensões `.lua / .js / .moon` para salvar no versão texto **[versão PRO]**
* `run` - Executa o projeto atual
* `resume` - Continua a execução do último projeto carregado
* `dir` - Exibe uma lista dos arquivos locais
* `cd` - Troca o diretório
* `mkdir` - Cria o diretório
* `folder` - Abre o diretório de trabalho no Sistema Operacional (Windows, Linux, MacOSX)
* `add` - Exibe a janela para abrir um arquivo e adicionar ao TIC
* `del <arquivo>` - Apaga o <arquivo> do sistema de arquivos
* `get <arquivo>` - Exibe a janela para salvar o arquivo
* `export [html | native | sprites | cover | map]` - Exportar HTML, compilação NATIVA do jogo ou sprites e outras imagens como .gif
* `import [sprites | cover | map]` - Importa sprites ou outras imagens a partir de um .gif
* `cls` - Limpa a tela
* `demo` - Instala cartuchos de demonstração
* `version` - Exibe a versão atual (0.60.3)
* `config [save | default]` - Exibe o editor de arquivo **config.tic**, utilize o parâmetro **save** para salvar a configuração atual, utilize **default** para editar o template padrão de cartuchos
* `keymap` - COnfigure o mapeamento do botãoes do teclado ([removido em versão mais novas](https://twitter.com/tic_computer/status/1004349470396571648))
* `surf` - Abri a busca de cartuchos

## Editor de Código

![Code Editor Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/code.gif)

### Metadata do Cartucho

``` lua
dofile("example.lua")                     -- Can be used to load a Lua file from the TIC-80 executable's directory.                    
-- title:  game title                     -- Briefly shows the name of the cart.
-- author: game developer                 -- Briefly shows who made the cart.
-- desc:   short description              -- Optional description of game, isn't necessary.
-- script: lua (or moon/wren/js/fennel)   -- Selects language. The default and most-used in TIC-80 is Lua.
-- input:  gamepad (or mouse or keyboard) -- Selects either gamepad or mouse or keyboard input usage. All the input types enabled by default.
-- saveid: MyAwesomeGame                  -- Allows save data to be shared within multiple games on a copy of TIC.
```
NOTES:
* The **title** and **author** tags and a **cover image** are **required** for uploading to the official website.
* If your code is in an external file, **dofile** must be placed in the very first line, before the metadata. 

It's good practice to declare all these tags at the top of your source code. You can use one of the other scripting languages that TIC-80 supports by adding one the following to the metadata:

* For [Moonscript](https://github.com/leafo/moonscript) support add `-- script: moon` tag  
* For [Javascript (ES5)](javascript) support add `// script: js` tag  
* For [Fennel](https://fennel-lang.org) support add `;; script: fennel` tag  
* For [Wren](http://wren.io/) support add `// script: wren` tag  

To enable [mouse input](mouse-input) only (and disable gamepad/keyboard input) add the `-- input: mouse` tag.

Using a unique saveid for your game will keep pmem instead of relying on MD5 hash.

You can download a quick function reference sheet suitable for viewing or printing here: [PDF](https://cdn.discordapp.com/attachments/290475506875367424/504321039732310031/tic80_reference.pdf) or [PNG](https://wow.thanos.church/i/9hx9.png)
### Special Functions
* [TIC](tic) - Main function called at 60 fps
* [SCN](SCN) - Called on every line render, has one parameter
* [OVR](OVR) - Called on every frame. You can draw things like a HUD on a separate layer (with own palette)

### Funcções
* [print](print) - Print string with system font
* [font](font) - Print string with font defined in foreground sprites
* [clip](clip) - Set screen clipping region
* [cls](cls) - Clear the screen
* [pix](pix) - Set/Get pixel color on the screen
* [line](line) - Draw line
* [rect](rect) - Draw filled rectangle
* [rectb](rectb) - Draw rectangle border
* [circ](circ) - Draw filled circle
* [circb](circb) - Draw circle border
* [spr](spr) - Draw sprite by ID, can be rotated or flipped
* [btn](btn) - Get gamepad button state in current frame
* [btnp](btnp) - Get gamepad button state according to previous frame
* [sfx](sfx) - Play SFX by ID on specific channel
* [key](key) - Get keyboard button state in current frame
* [keyp](keyp) - Get keyboard button state relative to previous frame
* [map](map) - Draw map region on the screen
* [mget](mget) - Get map tile index
* [mset](mset) - Set map tile index
* [music](music) - Play music track by ID
* [peek](peek) - Read a byte value from RAM
* [poke](poke) - Write a byte value to RAM
* [peek4](peek4) - Read a half byte value from RAM
* [poke4](poke4) - Write a half byte value to RAM
* [reset](reset) - Reset game to initial state (0.60)
* [memcpy](memcpy) - Copy bytes in RAM
* [memset](memset) - Set byte values in RAM
* [pmem](pmem) - Save integer value to persistent memory
* [trace](trace) - Trace string to the Console
* [time](time) - Returns how many milliseconds have passed since game started
* [mouse](mouse) - Get XY and press state of mouse/touch
* [sync](sync) - Copy modified sprites/map to the cartridge
* [tri](tri) - Draw filled triangle
* [textri](textri) - Draw triangle filled with texture
* [exit](exit) - Interrupt program and return to console

### Utilizando editor de código externos

There are two methods by which you can run code from an external Lua file:
1. add `dofile('game.lua')` as the first line of the built-in editor and place `game.lua` in the correct location:
  * For Windows, the file should be in the same folder as your your executable.
  * For Unix/Linux it should be in the directory from which you started the `tic` binary.
  * For Android you need to specify the full path to your Lua file. For example, `dofile('/sdcard/game.lua')`.
2.  use `tic cart.tic -code game.lua` [command line parameters](#command-line-arguments) to inject your code to the cartridge

[Visual Studio Code extension](https://marketplace.visualstudio.com/items?itemName=Gi972.tic80-vscode) for TIC-80 made by [@Gi972](https://github.com/Gi972)

[VSCode Extension for TIC-80 Pro Users](https://marketplace.visualstudio.com/items?itemName=justinwash.tic80-pro-vscode) made by [@Trifectuh](https://github.com/Trifectuh), forked from Gi972's extension above.

[API user snippets for Visual Studio Code](https://gist.github.com/Viza74/40a180155049dd26af378f51a92b6033) made by [@Viza74](https://github.com/Viza74)

[Visual Studio Code settings for TIC-80 game developers](https://github.com/AlRado/Visual-Code-TIC-80) - settings, user snippets, docs. Made by [@AlRado](https://github.com/AlRado)

[Sublime Text 3 package](https://github.com/AlRado/Sublime-TIC-80) - Syntax highlighting and auto-complete TIC-80 functions in Sublime Text. By [@AlRado](https://github.com/AlRado)

## Editor de Sprites

![Sprite Editor Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/sprite.gif)

You can define two 128x128 sprite sheets in the game, one for foreground objects and the other for backgrounds. The terms 'sprite' and 'tile' are used interchangeably as they are essentially the same thing although 'tile' is usually used when referring to sprites that make up the game map (if any).

At the top right, you'll see a slider for editing a 8x8, 16x16, 32x32, or 64x64 segment of a sprite sheet. There are also two tabs for selecting the **foreground** (FG) or **background** (BG) sheets. A new cart will initialize 2 frames of Ticsy's animation in the background set of sprites.

On the left is a sprite-drawing area and on the right is a view of the selected sprite sheet (FG or BG).

A number at top left shows the selected sprite index. On the far left is a brush size selector, ranging from 1 pixel to 4 pixels square. On the bottom of the tile editor is a basic drawing tool set.

* **Brush** draws on the selected tile.
* **Color Picker** chooses the color based on the pixel clicked.
* **Select** allows you to select any part of a sprite and move it around using the arrows near each edge of the drawing area
* **Fill** is a basic paint bucket tool. It allows you to fill in a mono-colored area of the tile with the current color.
* **Flip Horizontal** and **Flip Vertical** allow the tile to be flipped in either axis.
* **Rotate** allows you to rotate a tile 90 degrees clockwise.
* **Erase** clears the entire tile.

Below the tool set is a color selector with 16 colors. Starting the system or a new cart initializes the palette to the default **DB16**. On the right is an RGB editor button for the palette colors.

## Editor de Mapa

![Map Editor Demo](https://github.com/Redstoners/random/blob/master/tic-80/map_editor_demo.gif?raw=true)

## Editor de SFX (Efeitos Sonoros)

![SFX Editor Screen Capture](http://i.imgur.com/DBkl0C0.gif)

You can define 64 sound effects which also can be used in the _Music Editor_ as instruments.

Once in the editor you will see two inputs near the top, **Index** (IDX) and **Speed** (SPD). Index controls which sound effect you are editing (from 00 to 63) and Speed controls how fast that sound effect plays (from -4 to 03). Next, there are 4 ways to affect how your instrument sounds, on the left. These are: 

* **Wave** For changing the type of waveform your instrument uses. The options are a set of waveforms defined in the waveform tab of the editor. A new cartridge will already have waveforms setup for **Square**, **Triangle**, **Saw** or **Noise** (usually used for percussion, explosions etc)
* **Volume** How loud your instrument is. If you want your SFX to fade in or out, this is the way to do it.
* **Arpeggio** Changing note, relative to the base note played. This can be used to play through chords.
* **Pitch** Change the base note.

The **Octave** (OCT) option at the bottom changes the octave your keyboard plays in. You can play notes with the `Z` `S` `X` `D` `C` `V` `G` `B` `H` `N` `J` `M` keys. The keys are mapped as if the bottom row on a standard qwerty keyboard are one octave of a piano, with sharps and flats on the row above. Pressing `SPACE` will play your last played key.

The **Loop** function lets you repeat parts of your SFX. The first number controls the length of the loops (From 0-15) and the second number controls its position (Also 0-15). This will loop the current pattern for the selected option on the left. You can control the loops for all the options separately and they do not affect each other.

Call `sfx(id)` to run your sound effect

## Editor de Música

![Music Editor Screen Capture](http://i.imgur.com/Wr4vuRo.gif)

You can store up to 8 **tracks** (0 to 7) that act like separate pieces of music. The **tempo** is how fast the music will go in BPM (Beats Per Minute). Rows controls how many beats are in track.

To enter a note, click on a cell (or move to it using the arrow keys) and press a key on the bottom row of the keyboard in the same way you do in the SFX Editor. You can also enter notes from the next octave apart. Once you have entered a note it will carry on as long as there are no different notes or breaks. A **break** can be made by pressing `A` or `SPACE`. A **Note** on the track has four components. 

![Note on a track](http://i.imgur.com/ISN4t95.png) 

The first component is a letter from A to G which is the **note** (It can also have a # after to show that the note is sharp). The number next to it is the **octave** that note will be played in. Next to that there is an orange number from 00 to 63. This is the **index of the SFX voice** that note will use. Finally there is a single blue hexadecimal number. This is the **volume** of that note. F is 100% volume and 0 is 0%. **Effects** for notes and **Piano Mode** are in development.

You can press `SPACE` to preview the note you're currently on and `ENTER` to play the current frame.

![Music Editor Hotkeys](https://i.imgur.com/nG6D9vK.png)

## Atalhos

    ESC                     switch console/editor
    ALT+~                   show console
    ALT+1/F1                show code editor
    ALT+2/F2                show sprite editor
    ALT+3/F3                show map editor
    ALT+4/F4                show sfx editor
    ALT+5/F5                show music editor
    CTRL+PGUP/PGDOWN        switch to previous/next editor mode (0.70.0)
    F11/ALT+ENTER           fullscreen/window mode
    CTRL+R/ENTER            run current project
    CTRL+X/C/V              cut/copy/paste in the editors
    CTRL+S                  save cart
    ARROWS                  navigate in sprite editor, move map in map editor, navigate music tracker
    SHIFT                   show spritesheet in map editor
    CTRL+Z/Y                undo/redo changes
    CTRL+F                  find in code editor
    CTRL+G                  go to line in code editor
    CTRL+O                  show code outline
    F6                      toggle CRT filter
    F7                      assign cover image
    F8                      take a screenshot
    F9                      start/stop GIF video recording
    SHIFT+ENTER             play pattern from cursor position in the music editor

## Parâmetros de linha de comando

Native versions of TIC support some arguments when called from the command line or other programs (such as an external editor). Absolute and relative file paths are supported.

    tic80 .                                  use current directory as storage
    tic80 ../path/to/cart.tic                use ../path/to/ as storage and load cart.tic
    tic80 -code game.lua                     load and run the code without startup animation
    tic80 -code-watch game.lua               same as -code but also reload it when TIC is focused
    tic80 game.tic -code game.lua            load cartridge, inject the code and run without startup animation
    tic80 > log.txt                          all trace output is redirected to the named file
    tic80 | Out-File log.txt                 same as above for PowerShell users
    tic80 cart.tic -sprites blahblah.gif     inject sprites from the given gif format file to cart.tic
    tic80 -surf                              start TIC-80 in SURF mode
    tic80 -nosound                           start in silent mode
    tic80 -fullscreen                        start in fullscreen mode
    tic80 -skip                              skip startup animation (0.60.0)

## Plataformas Suportadas

TIC is developed with pure C language and with SDL and LUA libraries. It works on all popular platforms, including:

    HTML5               
    Windows             
    Windows 10 UWP      
    Linux 32/64bit      
    Android             
    Mac OS X            
    Raspberry Pi        
    Pocket CHIP         
    iOS (courtesy of CliffsDover and Bruno Philipe)
    libretro            

You can find the iOS/tvOS version here 
- 0.60.3: https://github.com/brunophilipe/TIC-80
- 0.45.0: https://github.com/CliffsDover/TIC-80

## Mods

There is a fork of TIC-80 that supports game scripting with the Brainfuck language. See https://github.com/lolbot-iichan/TIC-80/wiki for details and samples.

There is a fork of TIC-80 that supports exercises within Lua (with multiple unit tests, progress save, and other features) to help with teaching programming and game development. This university project was renamed 'FEUP-8' and can be found here [afonsojramos/feup-8](https://github.com/afonsojramos/feup-8/).


## Tradutores

* French translation (WIP)         : [GitHub @Red-Rapious](https://github.com/Red-Rapious/TIC-80/blob/master/README.md)
* Chinese translation              : [GitHub @Ark2000](https://github.com/Ark2000/TIC-80/blob/master/README.md)
* Brazilian Portuguese translation : [GitHub @h3nr1ke](https://github.com/h3nr1ke/TIC-80/blob/master/README.md)

## Créditos

* Filippo Rivato - [Twitter @HomineLudens](https://twitter.com/HomineLudens)  
* Fred Bednarski - [Twitter @FredBednarski](https://twitter.com/FredBednarski)  
* Al Rado - [Twitter @alrado2](https://twitter.com/alrado2)  
* Trevor Martin - [Twitter @trelemar](https://twitter.com/trelemar)  
* MonstersGoBoom - [Twitter @MonstersGoBoom](https://twitter.com/MonstersGo)  
* Matheus Lessa - [Twitter @matheuslrod](https://twitter.com/matheuslrod)  
* CliffsDover - [Twitter @DancingBottle](https://twitter.com/DancingBottle)  
* Frantisek Jahoda - [GitHub @jahodfra](https://github.com/jahodfra)  
* Guilherme Medeiros - [GitHub @frenetic](https://github.com/frenetic)  
* Andrei Rudenko - [GitHub @RudenkoArts](https://github.com/RudenkoArts)  
* Phil Hagelberg - [@technomancy](https://technomancy.us/colophon)  
* Rob Loach - [Twitter @RobLoach](https://twitter.com/RobLoach) [GitHub @RobLoach](https://github.com/RobLoach)
* Wade Brainerd - [GitHub @wadetb](https://github.com/wadetb)
* Paul Robinson - [GitHub @paul59](https://github.com/paul59)
