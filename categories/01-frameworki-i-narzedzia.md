# 01 · Frameworki i narzędzia (Modders Resources, Utilities)

Fundament: bez tego większość reszty listy nie ruszy. Legenda znaczków jest w [README](../README.md#legenda).

| Mod | Autor | Po co | NarrativeCore |
|---|---|---|---|
| [Fallout 4 Script Extender (F4SE)](https://www.nexusmods.com/fallout4/mods/42147) | F4SE Team | Wymagany przez większość modów z natywnym kodem; **nasz plugin też jest pluginem F4SE** | 🟢 wymóg projektu (F4SE 0.7.9 / runtime 1.11.240, patrz ENVIRONMENT.md moda) |
| [Address Library for F4SE Plugins](https://www.nexusmods.com/fallout4/mods/47327) | Ryan | Pozwala pluginom znajdować adresy w silniku niezależnie od wersji | 🟢 wymóg projektu (`version-1-11-240-0.bin`) |
| ⭐ [Armor and Weapon Keywords Community Resource (AWKCR)](https://www.nexusmods.com/fallout4/mods/6091) | Gambit77, Thirdstorm, Valdacil | Wspólny system słów kluczowych i craftingu dla modów pancerzy/broni; zależność Armorsmith Extended | 💡 słowa kluczowe na ekwipunku to gotowe „fakty" do klasyfikacji (np. kto nosi power armor) |
| [Mod Configuration Menu (MCM)](https://www.nexusmods.com/fallout4/mods/21497) | reg2k, Neanka, shadowslasher410 | Jedno menu ustawień dla wszystkich modów | 💡 kandydat na UI konfiguracji zamiast plików `narrativecore_*.txt` w `Documents\My Games` |
| [HUDFramework](https://www.nexusmods.com/fallout4/mods/20309) | registrator2000 | Pozwala wielu modom dodawać widżety HUD bez konfliktów | 💡 diagnostyka decyzji/nastroju na ekranie (Stage 5 roadmapy) |
| [RobCo Patcher](https://www.nexusmods.com/fallout4/mods/69798) | Zzyxzz | Łatanie danych gry konfiguracją (INI) zamiast pluginów ESP | 💡 możliwy sposób dodawania słów kluczowych/frakcji aktorom bez edycji rekordów; obsługa pakietów **niepotwierdzona** |
| [Workshop Framework](https://www.nexusmods.com/fallout4/mods/35004) | kinggath | Szybsze, stabilniejsze skrypty osad; baza Sim Settlements 2 | 🟡 skrypty osadników mogą sterować tymi samymi aktorami |
| [Settlement Menu Manager](https://www.nexusmods.com/fallout4/mods/24204) | cadpnq | Kategorie modów w menu budowania | 🟢 |
| [Settlement Keywords Expanded](https://www.nexusmods.com/fallout4/mods/12226) | Sharlikran | Dodatkowe kategorie budowania bez zmiany vanilla | 🟢 |
| [Better Console](https://www.nexusmods.com/fallout4/mods/26582) | Kassent | Konsola pokazuje form ID i plugin, który edytuje obiekt | 💡 narzędzie deweloperskie: szybkie ustalanie `Plugin\|LocalId` aktora do logów |
| [LooksMenu](https://www.nexusmods.com/fallout4/mods/12631) | Expired6978 | Rozszerzone tworzenie postaci | 🟢 (wersja pod 1.11 do sprawdzenia) |
| [Valdacil's Item Sorting](https://www.nexusmods.com/fallout4/mods/3877) | Valdacil | Sortowanie ekwipunku | 🟢 |
| [Achievements](https://www.nexusmods.com/fallout4/mods/12465) | Expired6978 | Osiągnięcia przy aktywnych modach | 🟢 |

## Narzędzia poza grą (nie są modami)

- **xEdit / FO4Edit** — już używany w projekcie (`C:\Users\quite\Tools\xEdit`); do wykrywania konfliktów rekordów między modami.
- **Mod Organizer 2** lub **Vortex** — zarządzanie listą; MO2 daje wirtualny system plików i łatwe profile (przydatne do testów „czysto" vs „pełna lista", patrz [integracja](../docs/NARRATIVECORE_INTEGRATION.md)).
- **Creation Kit** — potrzebny do autorskiego pluginu z pakietami (ADR-0005).

## Uwagi

- Wszystkie moda z natywną DLL (F4SE) muszą mieć wersję pod runtime **1.11.240**; sprawdzać zakładkę Files na Nexusie.
- Szukanie: [Nexus – wyszukiwanie](https://www.nexusmods.com/games/fallout4/mods?keywords=Mod%20Configuration%20Menu).
