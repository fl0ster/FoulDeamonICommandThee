# Jak zrobić grę na Game Boya w GB Studio
**Konferencja UJ · studenci informatyki · ~30 min**

| Część | Forma | Bloki | ⏱ |
|---|---|---|---|
| **I. Game Boy** | slajdy | 1–8 | ~14 min |
| **II. GB Studio na żywo** | alt-tab do projektu *Foul Deamon* | 9–15 | ~11 min |
| **III. Zakończenie** | slajdy | 16–18 | ~4 min |

Legenda: 🖼 slajd · 🎮 przykład z *Foul Deamon I Command Thee* · 🗣 główna myśl

---

# CZĘŚĆ I – GAME BOY (slajdy)

## 1. Intro ⏱ 1,5 min
- ✋ Kto grał na Game Boyu (choćby na emulatorze)?
- ✋ Kto miał Game Boya jako dziecko?
- Filip Loster, www.filiploster.com – gry hobbystycznie od 2011: gry mobilne, wiele game jamów.
- Na przykładzie *Foul Deamon I Command Thee* pokażę cały proces.

🗣 *Prawdziwa gra na 35-letnią konsolę jest dziś w zasięgu jednego weekendu.*

## 2. Historia i konkurencja ⏱ 2 min
🖼 Game Boy obok konkurencji → oś czasu kolejnych wersji konsoli

| Konsola | Rok | Ekran | Bateria |
|---|---|---|---|
| **Game Boy** | 1989 | 4 odcienie, bez podświetlenia | 4×AA, ~15–30 h |
| Atari Lynx | 1989 | kolor, podświetlany | 6×AA, ~4–5 h |
| Sega Game Gear | 1990 | kolor, podświetlany | 6×AA, ~3–5 h |
| Watara Supervision | 1992 | 4 odcienie | 4×AA |

- Najsłabszy technicznie, ale **tani, wytrzymały, wielokrotnie dłużej działał na bateriach**.
- Tetris w zestawie, potem Pokémon → **~119 mln** sprzedanych (GB + GBC).
- Kultowy – po 35 latach wciąż powstają nowe gry.

🗣 *Ograniczenia nie przeszkodziły – zdefiniowały platformę.*

## 3. Ograniczenia sprzętowe ⏱ 2,5 min
🖼 Model 3D Game Boya rozpada się na części, kolejne elementy z opisem

- **CPU:** Sharp SM83, ~4,19 MHz (podobny do Z80, ale to nie Z80)
- **RAM / VRAM:** 8 KB / 8 KB
- **Ekran:** 160 × 144 px, **4 odcienie**
- **Tile:** 8 × 8 px, max **384** unikalne w VRAM
- **Sprite'y:** 40 na ekranie, **max 10 na linię** → migotanie / znikanie
- **Sprite:** 3 kolory + przezroczystość
- **Dźwięk:** 4 kanały (2× pulse, wave, noise)
- **Brak framebuffera** – nie da się narysować pojedynczego piksela, wszystko to kafelki

🗣 *Ten slajd waży więcej niż cały RAM Game Boya.*

## 4. Jak PPU składa obraz ⏱ 1,5 min
🖼 3 warstwy rozłożone wizualnie + ile czasu jest na klatkę

1. **Background** – mapa 32×32 tile, sprzętowy scroll
2. **Window** – nieprzezroczysta warstwa na HUD, dialogi, menu
3. **Sprite'y (OAM)** – 40 obiektów: pozycja, tile, paleta, odbicie

- Obraz rysowany **linia po linii**, ~60 klatek/s (144 linie + 10 linii VBlank).
- Grafikę podmienia się w VBlank.

🗣 *Ekran to mozaika, nie płótno.*

## 5. Dwa słowa o grafice ⏱ 1,5 min
🖼 Background z gry na ekranie Game Boya z nałożoną siatką: odcienie + powtarzające się tile

- **Rysuj w siatce 8×8** i **powtarzaj kafelki** – liczą się tylko unikalne tile.
- **Dokładnie 4 kolory:** `#071821` · `#306850` · `#86C06C` · `#E0F8CF`
- **Dithering** = złudzenie dodatkowych odcieni.
- Narzędzia: **Piskel** (darmowy, w przeglądarce), **Aseprite**, **LibreSprite**.

## 6. Jak pisać gry na Game Boya ⏱ 1,5 min
🖼 3 kartridże – każdy robi grę inaczej

| Narzędzie | Jak | Charakter |
|---|---|---|
| **RGBDS** | asembler | pełna kontrola, jak w latach 90. |
| **GBDK-2020** | C | funkcje zamiast rejestrów, kompromis |
| **GB Studio** | wizualnie (+ opcjonalnie C) | prawdziwy ROM `.gb`, skupienie na grze |

🗣 *Od „wszystko sam” do „skupiam się na grze” – dziś ten drugi koniec.*

## 7. GB Studio 4.3.0 – przegląd ⏱ 1,5 min
🖼 Tabela plusów i minusów obok kartridża z logo GB Studio

| ✅ Plusy | ❌ Minusy |
|---|---|
| Darmowe, open source | Brak edytora pixel artu |
| Edytor drag & drop | Wydajność nie jest idealna |
| Wbudowany edytor muzyki | Twarde limity (aktorzy, tile…) |
| Skrypty z bloczków | |
| Eksport: `.gb`, web (też telefon), Analogue Pocket | |

## 8. Typy scen ⏱ 2 min
🖼 Różne typy scen wizualnie, obok siebie

| Typ | W skrócie |
|---|---|
| **Logo** | statyczny ekran, bez gracza |
| **Top Down 2D** | widok z góry, ruch po siatce w 4 kierunkach (Pokémon) |
| **Platformer** | grawitacja i skok, fizyka na suwakach (Mario) |
| **Adventure** | widok z góry, swobodny ruch w 8 kierunkach |
| **Shoot 'Em Up** | automatyczny scroll (shmup) |
| **Point and Click** | kursor zamiast postaci |

- Typy można mieszać w jednej grze.

---

# CZĘŚĆ II – GB STUDIO NA ŻYWO (alt-tab)

> 🖼 Na każdym slajdzie tej części: krótki prompt „→ pokazuję w edytorze” + tytuł bloku.
> Poniżej ściągawka: co kliknąć i co powiedzieć.

## 9. Game World ⏱ 1,5 min
- [ ] Cała mapa scen *Foul Deamon*
- [ ] Scena = tło + aktorzy + triggery + skrypty
- [ ] Strzałki = eventy **Change Scene** – przejść po 2–3 strzałkach

## 10. Sprites ⏱ 1,5 min
- [ ] Sprite gracza lub demona
- [ ] Klatki → **stany animacji** (idle, walk…) → kierunki (odbicie lustrzane = mniej tile)
- [ ] **Bounding box** – kolizja niezależna od grafiki

## 11. Palety ⏱ 1,5 min
- [ ] Zakładka **Palettes**: 4 odcienie → kolory na GBC
- [ ] Limity GBC: tło **8 × 4 = 32** kolory, sprite'y **8 × 3 = 24** (+ przezroczystość)
- [ ] 🎮 Ta sama scena: Game Boy vs Game Boy Color

## 12. Dialogi ⏱ 1 min
- [ ] **Display Dialogue** (avatar, kilka stron), **Choice / Menu** → wynik w zmiennej
- [ ] Zmienne w tekście, własny font i ramka
- [ ] Polskie znaki trzeba dorysować w foncie

## 13. Skryptowanie ⏱ 2,5 min
- [ ] 🎮 **Krok po kroku: skrypt poziomu z jabłkami**
- [ ] Scena: **On Init**
- [ ] Aktor: **On Interact**, **On Hit**, **On Update** (co klatkę – drogie!)
- [ ] Trigger: **On Enter / On Leave**
- [ ] Zmienne: globalne / lokalne / tymczasowe, 16-bit; If / Switch / Loop; Save / Load

## 14. Custom Scripts ⏱ 1,5 min
- [ ] 🎮 **Skrypt z poziomu ze skarpetkami i jak został rozwiązany**
- [ ] Wspólna logika → *Call Script* z wielu miejsc, parametry: zmienne, aktorzy
- [ ] Ograniczenia: brak wartości zwracanej (wynik przez zmienną), brak rekurencji

## 15. Debugger ⏱ 1,5 min
- [ ] Uruchomić grę → podgląd **zmiennych** na żywo
- [ ] **Zużycie pamięci** (ROM / RAM)
- [ ] GB Studio samo tnie grafikę na tile, usuwa duplikaty i ostrzega o limitach

---

# CZĘŚĆ III – ZAKOŃCZENIE (slajdy)

## 16. Ejecting – wyjście poza edytor ⏱ 1,5 min
🖼 Animacja na Game Boyu: co można dodać ekstra

- **Eject Engine** → silnik (C + asm) kopiowany do `assets/engine`, edytujesz dowolnie.
- Lżej: **pluginy** – własne bloczki bez ejectowania całości.
- Możliwości: własna fizyka, kamera i efekty rastrowe, parallax, audio, format zapisu, nowe typy scen.
- 🎮 Na jamie zostałem w ramach GB Studio, bez ejectowania. Gdybym wrócił do projektu: **wpisywanie własnego imienia na początku gry i zmiana go na końcu**.

## 17. Jak w to grać + game jam ⏱ 1,5 min
🖼 Najważniejsze punkty

**Gdzie zagrać:** emulatory (mGBA, SameBoy, Emulicious…) · web build (też telefon, dotyk) · FPGA (Analogue Pocket, ModRetro Chromatic) · prawdziwy Game Boy + flash cart

**Dlaczego na game jam:**
- Ograniczenia = **lekarstwo na feature creep**
- Skupienie na **gameplayu**, nie na technikaliach
- Mało grafiki do narysowania
- Gra, w którą **każdy zagra na wszystkim**
- Okazje: **GBJam** (itch.io), jamy GB Studio

🎮 *Foul Deamon* powstał na tygodniowym halloweenowym jamie w Spellkollektivet, bez stresu i pośpiechu.

## 18. Podsumowanie i Q&A ⏱ 1 min
🖼 Podziękowanie + QR kod do gry

1. Game Boy wygrał **dzięki** ograniczeniom.
2. GB Studio = prawdziwa gra na GB **bez kodu**, z furtką do C.
3. Idealna platforma na game jam.

- GB Studio: https://www.gbstudio.dev
- 🎮 Moja gra: https://aare.itch.io/foul-deamon-i-command-thee

**Dzięki! Pytania?**
