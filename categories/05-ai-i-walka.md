# 05 · AI, NPC i walka

Legenda w [README](../README.md#legenda). **To kategoria, która najbardziej styka się z NarrativeCore** — te mody piszą do tej samej warstwy (AI, pakiety, zachowania w walce). Szczegóły: [integracja](../docs/NARRATIVECORE_INTEGRATION.md).

| Mod | Autor | Po co | NarrativeCore |
|---|---|---|---|
| [real.AI](https://www.nexusmods.com/fallout4/mods/72923) | Thumblesteen | Usuwa ograniczenia percepcji NPC z portu konsolowego; wrogowie okrążają, chowają się, zasadzają | 🔴 przestawia ogólne zachowanie AI; wynik naszych eksperymentów (retreat, Confidence) może się różnić z nim i bez niego |
| [Untethered](https://www.nexusmods.com/fallout4/mods/72975) | Thumblesteen | Pakiet do real.AI: modyfikuje **tylko dane pakietów** — NPC wchodzą na podwyższenia i do budynków | 🔴 dotyka dokładnie tej warstwy co ADR-0005 (pakiety); sprawdzić w xEdit konflikty na rekordach `PACK` |
| [Kontekstowe AI skradania/wykrywania/walki (o14)](https://www.nexusmods.com/fallout4/mods/107069) | o14 | Bez skryptów i F4SE; pamięć, przeszukiwanie, ogień zaporowy, „push/retreat" | 🔴 część „retreat" pokrywa się z naszą akcją `Retreat`; autor deklaruje brak zmian w pakietach/NPC/questach |
| [F4AIO](https://www.nexusmods.com/fallout4/mods/57741) | — | Zachowanie **cywili** (nie walka) | 🟡 wpływa na NPC nie-bojowych, których też chcemy obserwować |
| [Better Locational Damage](https://www.nexusmods.com/fallout4/mods/3815) | Zzyxzz | Headshoty zależne od kalibru, krwawienie, stagger (treści dla dorosłych) | 🟡 zmienia dynamikę walki i zdrowia (progi near-death) |
| [Bullet Counted Reload System](https://www.nexusmods.com/fallout4/mods/41178) | shavkacagarikia | Przeładowanie nabój po naboju | 🟢 |
| [Realistic Survival Damage](https://www.nexusmods.com/fallout4/mods/333) | — | Obrażenia broni w Survival | 🟡 jak w [Gameplay](03-gameplay.md) |
| [Take Cover](https://www.nexusmods.com/fallout4/mods/10875) | — | Osłony dla gracza | 🟢 |
| [Mantella (Fallout 4)](https://www.nexusmods.com/fallout4/mods/79747) | YetAnotherModder (port) | Rozmowy głosowe z NPC przez LLM (STT + LLM + TTS), zewnętrzny proces | 💡/🟡 nakłada się na koncept System Two (też zewnętrzny proces LLM): konkurencja o zasoby, porty, model; możliwy most w przyszłości |
| [AI Follower Jessica](https://www.nexusmods.com/fallout4/mods/108257) | — | Towarzyszka offline/lokalnie, wymaga F4SE, GEPSE, STF, FBME | 🟡 przykład innego „AI companion" w F4SE |

## Wspomniane w wynikach, bez potwierdzonej strony

[Hardcore Rebalance](https://www.nexusmods.com/games/fallout4/mods?keywords=Hardcore%20Rebalance) (Gromdal), [Deadly Commonwealth Expansion](https://www.nexusmods.com/games/fallout4/mods?keywords=Deadly%20Commonwealth%20Expansion), [Better Sentry Guns](https://www.nexusmods.com/games/fallout4/mods?keywords=Better%20Sentry%20Guns) — wyszukiwanie Nexusa; nie sprawdzone.

## Rekomendacja

Dla własnego moda AI **wybrać jeden** mod ogólnego AI walki (real.AI *albo* o14), nie oba, i testować NarrativeCore w dwóch profilach: bez żadnego i z wybranym. Powód: nie da się rozróżnić, czy zmiana zachowania pochodzi od nas, czy od nich.
