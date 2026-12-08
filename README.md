# F4ModList

Lista modów do Fallout 4 (runtime **1.11.240**, F4SE 0.7.9), z którymi chcę grać po ukończeniu własnego moda **NarrativeCore** (`C:\Users\quite\CLionProjects\NarrativeCore-Fallout4`). Priorytet: immersja. Dla każdej kategorii: 6–15 pozycji z linkami i oceną zgodności z NarrativeCore.

⭐ = mody wybrane przez Ciebie (9). Dokument integracji: [docs/NARRATIVECORE_INTEGRATION.md](docs/NARRATIVECORE_INTEGRATION.md). Historia i decyzje: [HISTORY.md](HISTORY.md).

**Mój modpack (to, co faktycznie ładuję): [MODPACK.md](MODPACK.md).**

## Kategorie

| # | Kategoria | Plik | Wybory ⭐ |
|---|---|---|---|
| 01 | Frameworki i narzędzia | [categories/01-frameworki-i-narzedzia.md](categories/01-frameworki-i-narzedzia.md) | AWKCR |
| 02 | Poprawki i stabilność | [categories/02-poprawki-i-stabilnosc.md](categories/02-poprawki-i-stabilnosc.md) | — |
| 03 | Gameplay | [categories/03-gameplay.md](categories/03-gameplay.md) | True Sleep |
| 04 | Immersja | [categories/04-immersja.md](categories/04-immersja.md) | Pip-Boy Flashlight |
| 05 | AI, NPC i walka | [categories/05-ai-i-walka.md](categories/05-ai-i-walka.md) | — |
| 06 | Towarzysze | [categories/06-towarzysze.md](categories/06-towarzysze.md) | Everyone's Best Friend |
| 07 | Animacje | [categories/07-animacje.md](categories/07-animacje.md) | Lowered Weapons |
| 08 | Audio | [categories/08-audio.md](categories/08-audio.md) | Reverb and Ambiance Overhaul |
| 09 | Pogoda i oświetlenie | [categories/09-pogoda-i-oswietlenie.md](categories/09-pogoda-i-oswietlenie.md) | True Storms |
| 10 | Grafika i tekstury | [categories/10-grafika-i-tekstury.md](categories/10-grafika-i-tekstury.md) | — |
| 11 | Interfejs | [categories/11-interfejs.md](categories/11-interfejs.md) | Full Dialogue Interface |
| 12 | Pancerze i ubrania | [categories/12-pancerze-i-ubrania.md](categories/12-pancerze-i-ubrania.md) | Armorsmith Extended |
| 13 | Bronie | [categories/13-bronie.md](categories/13-bronie.md) | — |
| 14 | Osady | [categories/14-osady.md](categories/14-osady.md) | — |
| 15 | Crafting | [categories/15-crafting.md](categories/15-crafting.md) | — |
| 16 | Questy i nowe lokacje | [categories/16-questy-i-nowe-lokacje.md](categories/16-questy-i-nowe-lokacje.md) | — |
| 17 | Stworzenia i populacja NPC | [categories/17-stworzenia-i-npc.md](categories/17-stworzenia-i-npc.md) | — |

Kategorie Nexusa, których nie ma: ciała/twarze/włosy, cheaty, skórki, pojazdy — pominięte jako nieistotne dla immersji i projektu.

## Legenda

Kolumna **NarrativeCore** w każdej tabeli:

- 🟢 brak styku z tym, co robi nasz mod
- 🟡 do sprawdzenia w teście lub w xEdit
- 🔴 ryzyko kolizji (to samo AI, pakiety, towarzysze, osadnicy)
- 💡 coś, co NarrativeCore może wykorzystać

## Jak czytać linki

- Link `.../fallout4/mods/<ID>` = ID pochodzi ze źródła zbiorczego (lista z ID i autorami lub wynik wyszukiwania), strony nie otwierałem.
- Link `.../games/fallout4/mods?keywords=...` = wyszukiwanie Nexusa, bo nie znam ID. Sprawdź wynik ręcznie.
- Brak autora = źródło go nie podawało.

## Ważne ograniczenia

1. Nexus Mods zwraca HTTP 403 przy pobieraniu stron, więc **wersje, daty i zgodność z 1.11.240 nie są zweryfikowane**. Przed instalacją sprawdź zakładkę Files i komentarze.
2. Opisy pochodzą z list trzecich (PCGamesN, How To Video Game, wyniki wyszukiwania), nie z Nexusa.
3. Do weryfikacji dostępne są dwie ścieżki: ręcznie w przeglądarce albo przez rozszerzenie Claude in Chrome.

## Źródła

- [How To Video Game – 100 Best Fallout 4 Mods](https://howtovideogame.com/fallout-4-best-mods/) (lista z ID i autorami; główne źródło ID)
- [PCGamesN – The best Fallout 4 mods](https://www.pcgamesn.com/fallout-4/best-fallout-4-mods)
- [Nexus – How to Improve Audio With Mods](https://www.nexusmods.com/fallout4/articles/5255) (tylko przez wyniki wyszukiwania)
- [Nexus – Mods of the month](https://www.nexusmods.com/fallout4/mods/motm), [Nexus – top](https://www.nexusmods.com/fallout4/mods/top)
- Strony pojedynczych modów w wynikach wyszukiwania (real.AI, Untethered, Mantella, AFT, NAC, RobCo Patcher i inne)
- Repo moda: `README.md`, `ROADMAP.md`, `HISTORY.md`, `docs/ARCHITECTURE.md`, `docs/ENVIRONMENT.md`, `docs/adr/0005-executing-actions.md`
