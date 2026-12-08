# MODPACK: mój zestaw modów

Lista modów, które **faktycznie ładuję do gry** (nie kandydatów; ci są w [categories/](categories/) i [YOUTUBER_COLLECTION.md](YOUTUBER_COLLECTION.md)). Służy do odtworzenia setupu na innym komputerze. Kategorie te same co w [README](README.md).

Runtime gry: **1.11.240**, F4SE 0.7.9. Stan od 2026-12-08: czysta gra (NarrativeCore odłączony, patrz [HISTORY.md](HISTORY.md)).

## Legenda

- ☐ zaplanowany, jeszcze nie zainstalowany
- ✅ zainstalowany i sprawdzony (gra startuje, brak crasha)
- Kolejność w tabeli = proponowana kolejność instalacji i load order (wyżej = wcześniej).
- Kolumna **Wersja** wypełniam przy instalacji (wersja pliku z Nexusa), żeby setup dało się odtworzyć 1:1.
- Link `.../mods/<ID>` pochodzi z naszych list; `...mods?keywords=` to wyszukiwanie, bo nie znam ID. Zgodność z 1.11.240 trzeba sprawdzić w zakładce Files przed pobraniem.

---

## 01 · Frameworki i narzędzia

Tylko to, co jest wymagane przez mody z już wybranych kategorii. Reszta kategorii 01 dojdzie, gdy będzie potrzebna.

| Status | Mod | Autor | Wersja | Uwagi |
|---|---|---|---|---|
| ✅ | [F4SE](https://www.nexusmods.com/fallout4/mods/42147) | F4SE Team | 0.7.9 | już zainstalowany (`f4se_1_11_240.dll`); uruchamiać przez `f4se_loader.exe` |
| ☐ | [Address Library for F4SE Plugins](https://www.nexusmods.com/fallout4/mods/47327) | Ryan / Fudgyduff | 1.11.240 (2026-08-22) | plik **„Address Library - All In One"** (MAIN); instalować przez MO2. Pliki `.bin` usunięte z folderu gry; wymagany przez Addictol i pluginy F4SE |

## 02 · Poprawki i stabilność

Wybór: mody dobre same w sobie, każdy rozwiązuje osobny problem. Pominięte jako niesamodzielne lub nie-poprawki są wypisane niżej.

| Status | Mod | Autor | Wersja (Nexus, 2026-12-08) | Uwagi |
|---|---|---|---|---|
| ☐ | [Unofficial Fallout 4 Patch (UFO4P)](https://www.nexusmods.com/fallout4/mods/4598) | The Unofficial Patch Project Team | 2.2.2a (2026-08-18) | setki poprawek vanilla (skrypty, questy, AI); baza dla reszty. Plik: Main. Opcjonalny „Creations Bundle Patches" tylko jeśli używam Creations |
| ☐ | [Previsibines Repair Pack (PRP)](https://www.nexusmods.com/fallout4/mods/46403) | BenRierimanu | 81.11 (2026-11-21) | plik **„Full (1.11.240)"**; precombined/previs: FPS i mniej crashy. Ładować po UFO4P, przed modami zmieniającymi świat. Nowsza gałąź „Snapshot" 83.2 jest testowa, nie brać |
| ☐ | [Addictol](https://www.nexusmods.com/fallout4/mods/84214) | Dear Modding FO4, DoubleYouC | 1.8.0 (2026-11-02) | plik „Addictol 1.8.0" (+ osobno „Crash Logger", opcjonalny). Zastępuje Buffout 4, **nie łączyć** |
| ☐ | [High FPS Physics Fix](https://www.nexusmods.com/fallout4/mods/44798) | Antonix35 | 0.8.23 (2026-09-08) | fizyka niezależna od FPS; potrzebny powyżej 60 FPS. Plik: Main |
| ☐ | [Sprint Stuttering Fix](https://www.nexusmods.com/fallout4/mods/47760) | AntoniX | 1.6 (2026-08-22) | drgania podczas sprintu |
| ☐ | [Dialogue Freeze Fix - F4SE](https://www.nexusmods.com/fallout4/mods/105887) | tryname | 1.6.4 (2026-12-05) | zawieszanie dialogów; plugin F4SE |
| ☐ | [Flutter Flicker Fixer For Foliage](https://www.nexusmods.com/fallout4/mods/79853) | DoubleYou | 2.0 (2026-04-13) | migotanie roślinności. Dwa pliki: **wersja „PRP"** (bo używam PRP) albo „Vanilla" |
| ☐ | [This Made My Spline Stiff](https://www.nexusmods.com/fallout4/mods/98935) | DoubleYou | 1.0 (2025-12-06) | poprawka splajnów (kable, liny) |
| ☐ | [Motion Vector Fixes](https://www.nexusmods.com/fallout4/mods/98544) | doodlum | 1.0.4 (2025-12-21) | ma sens tylko z TAA/DLSS/FSR; w razie wątpliwości pominąć. Plik: Main + Update |
| ☐ | [Community Fixes Merged](https://www.nexusmods.com/fallout4/mods/74945) | The Community | 4.7.6 (2026-12-03) | zbiór drobnych poprawek (mesh bounds, cryo, projektyle, dźwięki), uzupełnia UFO4P. Sprawdzić w xEdit konflikty z UFO4P |

**Pominięte z 02 (świadomie):**

- Weapon Debris Crash Fix: Addictol prawdopodobnie już to łata; dodać tylko, jeśli crash wystąpi.
- Insignificant Object Remover: optymalizacja, nie poprawka błędu; wymaga dopasowania do PRP, więc nie na start.
- Texture Optimization Project: kompresja tekstur, trafia do kategorii 10 (grafika), nie tutaj.
- Upscaling Custom (jarari): wydajność/grafika, trafia do 10.
- Buffout 4: nie wspiera 1.11.x.

---

## 03 · Gameplay

_(pusto)_

## 04 · Immersja

_(pusto)_

## 05 · AI, NPC i walka

_(pusto)_

## 06 · Towarzysze

_(pusto)_

## 07 · Animacje

_(pusto)_

## 08 · Audio

_(pusto)_

## 09 · Pogoda i oświetlenie

_(pusto)_

## 10 · Grafika i tekstury

_(pusto)_

## 11 · Interfejs

_(pusto)_

## 12 · Pancerze i ubrania

_(pusto)_

## 13 · Bronie

_(pusto)_

## 14 · Osady i budowanie

_(pusto)_

## 15 · Crafting

_(pusto)_

## 16 · Questy i nowe lokacje

_(pusto)_

## 17 · Stworzenia i populacja NPC

_(pusto)_
