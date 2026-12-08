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
| ✅ | [Address Library for F4SE Plugins](https://www.nexusmods.com/fallout4/mods/47327) | Ryan / Fudgyduff | | pliki `version-1-11-240-0.bin` już są w `Data\F4SE\Plugins`; wymagany przez Addictol |

## 02 · Poprawki i stabilność

Wybór: mody dobre same w sobie, każdy rozwiązuje osobny problem. Pominięte jako niesamodzielne lub nie-poprawki są wypisane niżej.

| Status | Mod | Autor | Wersja | Uwagi |
|---|---|---|---|---|
| ☐ | [Unofficial Fallout 4 Patch (UFO4P)](https://www.nexusmods.com/fallout4/mods/4598) | Arthmoor / Unofficial Patch Project Team | | setki poprawek vanilla (skrypty, questy, AI); baza dla reszty |
| ☐ | [Previsibines Repair Pack (PRP)](https://www.nexusmods.com/fallout4/mods/46403) | BenRierimanu | | naprawia precombined/previs: lepszy FPS i mniej crashy; **ładować po UFO4P, przed modami zmieniającymi świat**; sprawdzić w opisie kolejność względem UFO4P |
| ☐ | [Addictol](https://www.nexusmods.com/fallout4/mods/84214) | perchik71 / DoubleYou | | crash fixy i optymalizacje dla 1.11.x, zastępuje Buffout 4. **Nie łączyć z Buffout 4** |
| ☐ | [High FPS Physics Fix](https://www.nexusmods.com/fallout4/mods/44798) | Antonix35 | | fizyka niezależna od FPS; potrzebny, jeśli gra działa powyżej 60 FPS |
| ☐ | [Sprint Stuttering Fix](https://www.nexusmods.com/fallout4/mods/47760) | AntoniX | | usuwa drgania podczas sprintu |
| ☐ | [Dialogue Freeze Fix - F4SE](https://www.nexusmods.com/games/fallout4/mods?keywords=Dialogue%20Freeze%20Fix) | tryname | | zawieszanie się dialogów; plugin F4SE, sprawdzić wersję pod 1.11.240 |
| ☐ | [Flutter Flicker Fixer For Foliage](https://www.nexusmods.com/games/fallout4/mods?keywords=Flutter%20Flicker%20Fixer%20For%20Foliage) | DoubleYou | | naprawia migotanie roślinności |
| ☐ | [This Made My Spline Stiff](https://www.nexusmods.com/games/fallout4/mods?keywords=This%20Made%20My%20Spline%20Stiff) | DoubleYou | | poprawka splajnów (kable, liny) |
| ☐ | [Motion Vector Fixes](https://www.nexusmods.com/games/fallout4/mods?keywords=Motion%20Vector%20Fixes) | doodlum | | poprawia wektory ruchu (duchy przy TAA/upscalingu); ma sens tylko, jeśli używam TAA/DLSS/FSR, w razie wątpliwości pominąć |
| ☐ | [Community Fixes Merged](https://www.nexusmods.com/fallout4/mods/74945) | społeczność | | **do weryfikacji**: z listy 02, ID niepotwierdzone; sprawdzić, czy nie dubluje UFO4P/Addictol |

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
