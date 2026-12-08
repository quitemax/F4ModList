# MODPACK: mój zestaw modów

Lista modów, które **faktycznie ładuję do gry** (nie kandydatów; ci są w [categories/](categories/) i [YOUTUBER_COLLECTION.md](YOUTUBER_COLLECTION.md)). Służy do odtworzenia setupu na innym komputerze. Kategorie te same co w [README](README.md).

Runtime gry: **1.11.240**, F4SE 0.7.9. Stan od 2026-12-08: czysta gra (NarrativeCore odłączony, patrz [HISTORY.md](HISTORY.md)). Menedżer: Mod Organizer 2 (portable, `C:\Modding\MO2`, profil `Default`), patrz [docs/MO2_SETUP.md](docs/MO2_SETUP.md).

## Legenda

- ☐ zaplanowany, jeszcze nie zainstalowany
- 📦 zainstalowany w MO2, jeszcze nietestowany w grze
- ✅ zainstalowany i sprawdzony (gra startuje, `f4se.log` potwierdza załadowanie pluginów, brak crasha)
- Kolejność w tabeli = proponowana kolejność instalacji i load order (wyżej = wcześniej).
- Kolumna **Wersja** wypełniam przy instalacji (wersja pliku z Nexusa), żeby setup dało się odtworzyć 1:1.
- Link `.../mods/<ID>` pochodzi z naszych list; `...mods?keywords=` to wyszukiwanie, bo nie znam ID. Zgodność z 1.11.240 trzeba sprawdzić w zakładce Files przed pobraniem.

---

## 01 · Frameworki i narzędzia

Tylko to, co jest wymagane przez mody z już wybranych kategorii. Reszta kategorii 01 dojdzie, gdy będzie potrzebna.

| Status | Mod | Autor | Wersja | Uwagi |
|---|---|---|---|---|
| ✅ | [F4SE](https://www.nexusmods.com/fallout4/mods/42147) | F4SE Team | 0.7.9 | w folderze gry (`f4se_1_11_240.dll`); uruchamiać przez `f4se_loader.exe` z MO2 |
| ✅ | [Address Library for F4SE Plugins](https://www.nexusmods.com/fallout4/mods/47327) | Ryan / Fudgyduff | 1.11.240 | plik „All In One"; wymagany przez Addictol i pluginy F4SE |
| ✅ | [Dear Modding UI](https://www.nexusmods.com/fallout4/mods/108874) | Dear Modding | 0.2.5 | menu w grze (ImGui), dołożone razem z Addictol; plugin F4SE |

## 02 · Poprawki i stabilność

Wybór: mody dobre same w sobie, każdy rozwiązuje osobny problem. Pominięte jako niesamodzielne lub nie-poprawki są wypisane niżej.

Kolejność = load order z MO2 (stan 2026-12-08). Plugin PRP to `PPF.esm` + `PRP.esp`.

| Status | Mod | Autor | Wersja | Pliki / uwagi |
|---|---|---|---|---|
| ✅ | [Unofficial Fallout 4 Patch (UFO4P)](https://www.nexusmods.com/fallout4/mods/4598) | The Unofficial Patch Project Team | 2.2.2a | Main. Wymaga wszystkich DLC (zainstalowane 2026-12-08). Baza dla reszty |
| ✅ | [Previsibines Repair Pack (PRP)](https://www.nexusmods.com/fallout4/mods/46403) | BenRierimanu | 81.11 | „Full (1.11.240)". Ładować po UFO4P |
| ✅ | [Community Fixes Merged](https://www.nexusmods.com/fallout4/mods/74945) | The Community | 4.7.6 | Main. Sprawdzić w xEdit konflikty z UFO4P |
| ✅ | [Flutter Flicker Fixer For Foliage](https://www.nexusmods.com/fallout4/mods/79853) | DoubleYou | 2.0 | wersja PRP (`Flutter Flicker Fixer For Foliage.esp`) |
| ✅ | [Addictol](https://www.nexusmods.com/fallout4/mods/84214) | Dear Modding FO4, DoubleYouC | 1.8.0 | „Addictol 1.8.0". Zastępuje Buffout 4, **nie łączyć**. Bez pluginu ESP (tylko DLL) |
| ✅ | [High FPS Physics Fix](https://www.nexusmods.com/fallout4/mods/44798) | Antonix35 | 0.8.23 | Main; bez ESP |
| ✅ | [Sprint Stuttering Fix](https://www.nexusmods.com/fallout4/mods/47760) | AntoniX | 1.6 | bez ESP |
| ✅ | [Dialogue Freeze Fix - F4SE](https://www.nexusmods.com/fallout4/mods/105887) | tryname | 1.6.4 | plugin F4SE, bez ESP |

**Pominięte z 02 (świadomie):**

- This Made My Spline Stiff i Motion Vector Fixes: decyzja właściciela, nie instalować (Motion Vector Fixes i tak miał sens tylko z TAA/DLSS/FSR).
- Insignificant Object Remover, Texture Optimization Project, Upscaling Custom, Weapon Debris Crash Fix, Buffout 4: powody jak niżej.
- Weapon Debris Crash Fix: Addictol prawdopodobnie już to łata; dodać tylko, jeśli crash wystąpi.
- Insignificant Object Remover: optymalizacja, nie poprawka błędu; wymaga dopasowania do PRP, więc nie na start.
- Texture Optimization Project: kompresja tekstur, trafia do kategorii 10 (grafika), nie tutaj.
- Upscaling Custom (jarari): wydajność/grafika, trafia do 10.
- Buffout 4: nie wspiera 1.11.x.

---

## 03 · Gameplay

Mody dobre same w sobie i niezależne od trybu Survival. Wszystkie zweryfikowane przez Nexus API (2026-12-08), aktualizowane w 2025–2026.

| Status | Mod | Autor | Wersja | Pliki / uwagi |
|---|---|---|---|---|
| ☐ | [True Sleep - F4SE](https://www.nexusmods.com/fallout4/mods/110344) ⭐ | ginoblade0 | 2.3.0 (2026-11-01) | mój wybór; plugin F4SE |
| ☐ | [Fallsouls - Unpaused Game Menus](https://www.nexusmods.com/fallout4/mods/29119) | Kassent | 1.2.0 (2025-12-31) | gra nie pauzuje w menu (Pip-Boy, ekwipunek); plugin F4SE |
| ☐ | [VATS Unchained - F4SE](https://www.nexusmods.com/fallout4/mods/109665) | Zzyxzz | 1.2.6 (2026-11-29) | zdejmuje ograniczenia VATS; plugin F4SE. Nie łączyć z Classic V.A.T.S. |
| ☐ | [ZP's Lootable Containers](https://www.nexusmods.com/fallout4/mods/110517) | zlostnypopolnik | 06 (2026-12-06) | więcej przeszukiwalnych pojemników; sprawdzić, czy nie potrzebuje wariantu „Destructible" (111391) |
| ☐ | [Terminals Lock Up](https://www.nexusmods.com/fallout4/mods/82225) | bp42s | 1.3.0 (2026-05-25) | blokada terminala po błędnych próbach hackowania |

**Do decyzji (nie dodane do tabeli):**

- **Start gry:** [SKK Fast Start new game](https://www.nexusmods.com/fallout4/mods/29227) (v021, 2025-04) pomija intro i daje szybki start; albo [Start Me Up Redux](https://www.nexusmods.com/fallout4/mods/56984) (v9.2, 2026-07), który dodaje alternatywne starty, ale mocniej ingeruje w dialogi. Wybrać najwyżej jeden.
- **Tryb Survival:** jeśli grasz na Survival, dochodzą [Unlimited Survival Mode - F4SE](https://www.nexusmods.com/fallout4/mods/26163) (1.6.0, 2025-12) i [Survival Options](https://www.nexusmods.com/fallout4/mods/14650) (1.7.1, 2017). Bez Survivala pomijam oba.
- **Campsite** ([11734](https://www.nexusmods.com/fallout4/mods/11734), 1.0.4, 2022): ogniska i namioty, pasuje do immersji, ale ma 4 lata; wersję pod 1.11.240 trzeba sprawdzić w komentarzach.

**Pominięte z 03:**

- Classic V.A.T.S. (2015), Take Cover (2016, beta), Legendary Modification (2015), Another Life (2016), Realistic Survival Damage (2018): stare, bez aktualizacji pod 1.11.x.
- Horizon (1.9.4d): to baza całej zawartości (overhaul), nie dodatek; decyzja na osobną rozmowę.
- Carry Weight Modifications: cheat.
- Bastion, Feral Infestations, Bodycam, Skip Kellogg's Memories (nie znalazłem ID): na razie poza zakresem.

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
