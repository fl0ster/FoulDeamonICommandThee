- Presentation Draft

- Pytania do publicznosci
-- Zapytac kto gral na gejmboju?
-- Zapytac kto mial gejboja jako dziecko?

- Historia:
	-- Gejboj zaddebiutowal w 1989 roku
	-- Nie byl jedynym przenosnym urzadzeniem do grania
	-- Konkurencja:
	--- GameBoy
	--- Supervision
	--- Lynx
	--- GameGear

- W porownaniu do konkurencji, byl najslabszy
	-- Ale wlasnie dzieki tym ograniczeniom stal sie najbardziej popularny
	-- Obecnie posiada status urzadzenia kultowego, i po ponad 30 latach nadal powstaja na niego nowe gry

- Ograniczenia techniczne game boya
	-- 160 × 144 pixels.
	-- Color Palette: 4 shades of green/gray (DMG) or up to 32,768 colors with 4 colors per tile (Game Boy Color).
	-- Tiles: All backgrounds and characters are built from 8 × 8 pixel tiles. The console can hold a maximum of 384 unique tiles in VRAM at one time.
	-- Sprites: Up to 40 movable sprites on screen total, with a strict hardware limit of 10 sprites per horizontal scanline (exceeding 10 causes sprites to flicker or vanish).
	-- No pixel addressable framebuffer

- Jak jest budowana scena na ekranie:
	-- The PPU builds the 160 × 144 image on the fly every frame from:
	-- Tile data (VRAM): 2-bit-per-pixel 8 × 8 pixel patterns (4 shades on DMG) stored in Video RAM.
	-- Tilemaps (Background and Window): Grids of tile indices that tell the PPU which 8 × 8 tile goes where on the playfield.
	-- OAM (Sprites): Up to 40 entries holding X/Y position, tile index, and flags, evaluated per scanline.

- Kreatywne przyklady obejscia tych ograniczen
	-- Super Mario Bros. reusing the same 8×8 background tiles with green or white palettes for bushes and clouds,
	-- Enemy Sprites Used as UI Borders (Chrono Trigger): To save sprite memory during menus, Chrono Trigger constructed decorative window corners and borders out of repurposed enemy sprite tiles rather than dedicating separate graphics to UI frames.

- How to write a gameboy game

	-- Assembly: The standard assembler and linker for writing native Z80-like assembly. Almost all commercial 1990s Game Boy games were written with similar assemblers.

	-- GBDK-2020  (Game Boy Development Kit): A modern C compiler and library suite that abstracts hardware registers into readable functions for sprites, backgrounds, and joypad input.

	-- GB Studio: A free, drag-and-drop game creator that outputs real .gb ROM files. It handles graphics conversion, audio, and physics automatically, though you can eject to C code if you need custom engine behavior.


- GB Studio 4.3.0 wprowadzenie
-- Drag And Drop Edytor
-- Wbudowany edytor muzyki
-- Wizualny bloczkowy system programowania
-- Niestety nie ma edytora pixelartu
-- Wydajnosc nie bedzie idealna
-- Ma limity

- GBStudio: Game World
-- Wytlumaczyc ze to taka plansza zbierajaca wszystkie sceny
-- Pokazac przebitke z mojej gry
-- Opisac strzalki ktore prowadza miedzy scenami

- Opisac typy scen
	-- Logo Scene: TODO: explain
	-- Top Down 2D: TODO: explain
	-- Platformer: TODO: explain
	-- Adventure: TODO: explain
	-- Shootem-Up: TODO: explain

- GBStudio: Zakladka sprites
-- Opisac ze tu mozna zdefiniowac klatki, stany, kolizje

- Dwa slowa o arcie
- Dobrze operowac na kratce 8x8 zeby sie wpasowac w tajle
-- Kolory musza byc: 
	• #071821 (Darkest / Black)
	• #306850 (Dark)
	• #86c06c (Light)
	• #e0f8cf (Lightest / White)
- Dobrze zeby tool mial wsparcie do dihteringu
-- https://www.piskelapp.com/p/create/sprite/

- Zakladka Palettes
-- Definiuje kolory, i jak beda mapowane na gameboy color
-- Na gameboy color beda przemapowane w palecie jaka sie wybierze
--- 8 active background palettes 
--- 8 active sprite palettes (4 colors each) at any given moment in that scene
--- For background 32 colors
--- For foreground, 8 palettes, 3 colors 245 colors (1 for transparency)

- Zakladka Dialogi

- Skryptowanie
-- Opisac eventy scen
-- Opisac eventy aktorow
-- Opisac tworzenie zmiennych 

- Opisac tworzenie skryptow, wolanie skryptow
-- Opisac limity zwiazane z przekazywaniem parametrow do skryptow

- Opisac prefaby

- Debugger
-- Pokazac wizualny debuger, ze pokazuje ile sie miesci w pamieci
-- Opisac ze debugger automatycznie pakuje grafiki na tajle


- Ejecting from GB Studio
	-- copies files into assets/engine
	-- Write custom blocks for GB Studio UI
	--- Custom Physics & Movement: Tweak gravity, jump arcs, acceleration, collision hitboxes, or platformer/top-down movement physics beyond what the editor sliders allow.
	--- Rendering & Camera Effects: Implement custom screen transitions, scanline raster effects, parallax scrolling layers, or custom sprite animation logic.
	--- Audio & Save Behavior: Customize sound channel priority, add custom sound effects via raw register writes, or change how SRAM save data is structured and validated.

- Zachecic na koniec do zrobienia gry na gameboya podczas game jamu jako fajny sposob na feature creep, sfocusowanie sie na faktycznym gejmpleju bez rozpraszania sie technikaliami, oraz zrobienie gry w ktora mozna zagrac na wszystkim

-- Jak mozna grac w gry gameboya?
	--- Bardzo duzo latwo dostepnych emulatorow
	--- Web build
	--- Web build a wsparcie dla telefonu, mozna grac na komorce
	--- FPGA konsole
	--- Programowalne Kartridze
	---- Na przyklad: https://www.zedlabz.com/en-eu/products/8mb-128kb-fram-programmable-flash-cart-mbc3-with-rtc-battery-mbc5-option-via-solder-bridge-for-nintendo-game-boy-bennvenn?variant=43867578171644