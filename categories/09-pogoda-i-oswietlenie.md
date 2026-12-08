# 09 · Pogoda i oświetlenie (Weather and Lighting)

Legenda w [README](../README.md#legenda). **Mody pogody wykluczają się wzajemnie** — wybierz jeden system pogody.

## Pogoda (wybierz jeden)

| Mod | Autor | Po co | NarrativeCore |
|---|---|---|---|
| ⭐ [True Storms – Wasteland Edition](https://www.nexusmods.com/fallout4/mods/4472) | fadingsignal | Burze, deszcz, grzmoty, mgła, burze radiacyjne i pyłowe (2.0.4, 27.09.2026) | 🟢 💡 aktualna pogoda (EDID) jako „fakt świata" dla System Two |
| [Vivid Weathers](https://www.nexusmods.com/fallout4/mods/15466) | Mangaclub | 75+ pogód, pory roku, holotape pogody | konflikt z True Storms (alternatywa) |
| [NAC – Natural and Atmospheric Commonwealth](https://www.nexusmods.com/fallout4/mods/7657) | — | All-in-one pogoda + oświetlenie + wizualia, ESM do wyboru modułów | konflikt z True Storms (alternatywa); ID z wyniku wyszukiwania, do potwierdzenia |

## Oświetlenie (kompatybilne z True Storms)

| Mod | Autor | Po co | NarrativeCore |
|---|---|---|---|
| [Darker Nights](https://www.nexusmods.com/fallout4/mods/191) | unforbidable | Naprawdę ciemne noce i wnętrza | 🟡 mniej światła → zmienia widzialność w walce i skradaniu |
| [Enhanced Lights and FX (ELFX)](https://www.nexusmods.com/fallout4/mods/13596) | Anamorfus | Klimatyczne światła we wnętrzach | 🟡 jw. |
| [Ultra Interior Lighting](https://www.nexusmods.com/fallout4/mods/22101) | gargorias | Tysiące świateł z cieniami we wnętrzach | 🟡 wydajność; konkuruje z ELFX (wybrać jeden) |
| [Lightweight Lighting](https://www.nexusmods.com/fallout4/mods/57680) | SpringHeelJon | Pogoda i oświetlenie bez zmian w komórkach | konflikt z pogodą wyżej |
| [Fallout 4 Enhanced Color Correction](https://www.nexusmods.com/fallout4/mods/5060) | ChaosWWW | Głębsze cienie, żywsze światła | 🟢 |
| [Brighter Settlement Lights](https://www.nexusmods.com/fallout4/mods/2494) | Elvani | Większy zasięg świateł warsztatu | 🟢 |
| FO4GED 2026 | — | Pakiet wizualny (pogoda, oświetlenie, latarka); wymieniony w wynikach — [wyszukaj](https://www.nexusmods.com/games/fallout4/mods?keywords=FO4GED) | niepotwierdzone |

Zobacz też: Pip-Boy Flashlight ⭐ w [Immersji](04-immersja.md).

## Uwagi

- Ciemniejsze noce + latarka Pip-Boya zmieniają, kiedy NPC widzi gracza. Nasza heurystyka widoczności (commit „Fix flapping sight heuristic") nie powinna zakładać stałych warunków oświetlenia.
