# 02 · Poprawki błędów i stabilność (Bug Fixes)

Legenda w [README](../README.md#legenda). Ta kategoria jest nieimersyjna, ale przy ~50+ modach i własnym pluginie F4SE to ona decyduje, czy w ogóle da się grać i diagnozować crashe.

| Mod | Autor | Po co | NarrativeCore |
|---|---|---|---|
| [Unofficial Fallout 4 Patch (UFO4P)](https://www.nexusmods.com/fallout4/mods/4598) | Unofficial Patch Project Team | Setki poprawek błędów vanilla, w tym skryptów i AI | 🟡 poprawia rekordy/skrypty, które sondujemy (questy, osadnicy) — porównać wyniki sond z nim i bez |
| [Community Fixes Merged](https://www.nexusmods.com/fallout4/mods/74945) | społeczność | Zbiór drobnych poprawek w jednym pluginie | 🟢 |
| [Addictol](https://www.nexusmods.com/fallout4/mods/84214) | Dear Modding FO4, DoubleYou | Naprawa crashy i optymalizacje dla aktualnych wersji | 🟡 działa w tym samym procesie co nasz plugin; logi crashy pomogą diagnozować nasze błędy; sprawdzić, czy nie hookuje tych samych miejsc |
| [High FPS Physics Fix](https://www.nexusmods.com/fallout4/mods/44798) | Antonix35 | Fizyka niezależna od FPS | 🟢 |
| [Previsibines Repair Pack (PRP)](https://www.nexusmods.com/fallout4/mods/46403) | BenRierimanu | Odbudowa precombined/previs | 🟢 (ważne dla wydajności; kolejność względem modów zmieniających świat) |
| [Weapon Debris Crash Fix](https://www.nexusmods.com/fallout4/mods/48078) | Antonix35 | Crash przy opcji Weapon Debris | 🟢 |
| [Sprint Stuttering Fix](https://www.nexusmods.com/fallout4/mods/47760) | AntoniX | Usuwa limit prędkości powodujący drgania sprintu | 🟢 |
| [Insignificant Object Remover](https://www.nexusmods.com/fallout4/mods/9835) | AKcelsior | Usuwa drobne obiekty proceduralne (wydajność) | 🟢 |
| [Texture Optimization Project](https://www.nexusmods.com/fallout4/mods/978) | torcher | Kompresja tekstur vanilla | 🟢 |

## Nie instalować (dla 1.11.240)

- [Buffout 4](https://www.nexusmods.com/fallout4/mods/47359) — wg źródła wspiera tylko 1.10.162/1.10.163; dla 1.11.x zamiast niego Addictol. **Nie łączyć obu.**

## Uwagi

- Przy własnym pluginie warto mieć crash logger; po instalacji sprawdzić `f4se.log` i logi Addictola po pierwszym uruchomieniu z naszą DLL.
- Wiele pozycji ma „Next-Gen/AE" warianty — czytać opis pliku.
