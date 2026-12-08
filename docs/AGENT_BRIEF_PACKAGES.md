# Brief dla agenta w repo NarrativeCore: pakiety AI i mody z listy

Adresat: agent pracujący w `C:\Users\quite\CLionProjects\NarrativeCore-Fallout4`.
Cel: ustalić **gdzie szukać wiedzy o pakietach** i **które pakiety (i wzorce ich przydzielania) da się wykorzystać**, opierając się na istniejących modach z tej listy ([README](../README.md)).

**Status wiedzy:** to jest plan badań, nie wyniki. Nazwy modów i hipotezy o ich działaniu pochodzą z opisów na stronach i z ogólnej wiedzy o Creation Engine; nic nie było tu otwierane w xEdit. Każdy punkt oznaczony „sprawdź" wymaga dowodu z danych (plik, rekord, log), zanim trafi do ADR.

## 0. Co już wiadomo (z repo moda)

- `PutCreatedPackage`/`SetRunOncePackage` z pluginu: 10 z 10 prób nieudanych, nie rozwijać (ADR-0005, „Flee key").
- Niewykluczona droga: pakiet przypisany przez **quest z aliasem** (np. reference collection alias z listą pakietów), czyli autorski plugin. Nietestowana.
- Pakiety w xEdit: 4863 rekordów `PACK`, dump w `C:\Users\quite\Tools\xEdit\packages_dump.txt` (746 012 linii, poza repo), skrypt `tools/xedit/DumpPackages.pas`.
- Szablony: FleeFrom 9 (`00039A34`), FleeTo 13, HoldPosition 153.
- Kandydaci z ADR-0005: flee `WorkshopChildFlee` `00214028`, `DN136_Flee` `001D4388` (uciekają od `PlayerRef`, więc nie nadają się wprost); hold `REHoldPosition` `001ACFA9`, `GenericBrawlHoldPosition` `000AC06C`, `DefaultStayAtEditorLocationTightRadius` `00217B6C`; ogólne `DefaultMasterPackage` `00042A1C`, `DefaultCombatMasterPackage` `00042240`.

## 1. Gdzie szukać (lokalnie, w kolejności)

1. `packages_dump.txt` — pola: szablon, warunki, cel, lokalizacja, flagi, interrupt override. Przefiltrować po `FleeFrom`, `FleeTo`, `HoldPosition`, `Sandbox`, `Travel`, `Follow`.
2. `<Fallout 4>\Data\Scripts\Source\*.psc` (`Actor.psc`, `FollowersScript.psc`, `WorkshopNPCScript.psc`, `WorkshopParentScript.psc`, `ObjectReference.psc`) — jak vanilla zmienia pakiety: `EvaluatePackage`, `SetOverrideName`, funkcje aliasów i `ForceRefTo`. Szukać też `AddPackage`/`ApplyPackage`-podobnych wzorców i aliasów typu `RefCollectionAlias`.
3. Quest Followers `000289E4` i jego aliasy w xEdit: jak towarzysz dostaje pakiety „follow/wait/travel" (to jest najbliższy istniejący wzorzec „quest + alias + pakiet").
4. Questy workshop/osadników (WorkshopParent, `WorkshopNPC*`): jak osadnik dostaje pakiet przypisania do pracy.
5. Questy Random Encounter (prefiks `RE` w nazwach, np. `REHoldPosition`): wzorzec pakiet w aliasie dla tymczasowego zachowania.
6. Pliki ESP/ESM modów z tej listy otwarte w xEdit (sekcja 2). Przy zwykłym ładowaniu: zakładka „Referenced By" na pakiecie pokazuje, kto go używa.
7. Online (Creation Kit wiki): strony o AI Packages, Package Templates i Procedures — dla znaczenia pól, których CommonLibF4 nie definiuje. Tylko jako uzupełnienie dowodu z danych.

## 2. Mody do zbadania i co z każdego wyciągnąć

Kolejność wg wartości dla projektu. Wszystkie w xEdit tylko do odczytu.

| Mod (kategoria) | Hipoteza | Co wyciągnąć |
|---|---|---|
| Untethered (AI) | Zmienia wyłącznie dane pakietów (opis autora) | Które `PACK` edytuje i jak (flagi, warunki, lokalizacja); czy dotyka pakietów, które chcemy użyć |
| real.AI (AI) | Ogólne AI; nie wiadomo, czy ruszy pakiety/style walki | Lista edytowanych rekordów (`PACK`, `CSTY`, ustawienia gry); wartości `Confidence`/`Aggression` |
| AI o14 (AI) | Wg autora bez zmian w pakietach/NPC/questach | Potwierdzić (porównać lista rekordów); skąd „retreat" — pewnie ustawienia gry/style walki |
| Amazing Follower Tweaks / Follower Overhaul (Towarzysze) | Sterowanie towarzyszami przez skrypty i aliasy | Jak przypisuje pakiety do aliasów; jakie szablony (Follow/Sandbox/HoldPosition) |
| Everyone's Best Friend ⭐ (Towarzysze) | Dodatkowy slot towarzysza | Czy edytuje quest Followers i jego aliasy |
| NPCs Travel (Immersja) | Dużo pakietów Travel dla podróżników | Przykład autorskich pakietów Travel z aliasami; wzorzec tworzenia |
| Better Settlers, Settler-Built Settlements, Sim Settlements 2 (Osady) | Pakiety pracy i budowy osadników | Wzorce przypisania pakietu osadnikowi |
| NPC Change Clothes (Immersja) | Harmonogram bez pakietów AI? | Czy używa pakietów, czy tylko skryptów |
| Heather Casdin, Outcasts and Remnants (Questy) | Nowe towarzyszki/frakcje z własnymi pakietami | Przykład kompletnego pakietu „follow/wait" w obcym modzie |
| True Sleep ⭐ (Gameplay) | Plugin F4SE dotyczący snu | Czy ESP istnieje i dotyka pakietów Sleep |

## 3. Pytania do rozstrzygnięcia dla każdego kandydata pakietu

1. Szablon i procedura (`Package Template`); jakie dane lokalizacji i celu (stałe czy parametr)?
2. Czy cel jest **parametryzowalny** (alias/odwołanie) czy zaszyty (jak `PlayerRef` w `DN136_Flee`)?
3. Warunki i flagi (interrupt override Combat, `Must complete`, `Once per day`, `Allow swimming`…).
4. Kto go przydziela w vanilla/modzie (Referenced By): quest, alias, lista pakietów NPC, skrypt?
5. Czy przydział przez **alias z reference collection** da się zrobić bez edycji rekordów vanilla NPC?
6. Czy mod z listy już zajmuje ten sam pakiet/NPC (konflikt rekordów na `PACK`/`NPC_`)?
7. Co wiemy z logów gry (sondy pakietów), a co tylko z danych statycznych?

## 4. Co wykorzystać (kierunek, do potwierdzenia)

W kolejności prawdopodobnej użyteczności:

1. **Wzorzec „quest + reference collection alias + pakiet"** — skopiować strukturę z Followers/RE/Workshop do autorskiego pluginu (ESL), zamiast szukać gotowego pakietu ucieczki. Gotowe pakiety flee uciekają od gracza.
2. **Pakiety hold/stay** (`REHoldPosition`, `GenericBrawlHoldPosition`, `DefaultStayAtEditorLocationTightRadius`) jako baza pod `HoldPosition`. Sprawdzić, czy parametryzowalne.
3. **Własny pakiet FleeFrom** z celem „najbliższy wróg"/alias, jeśli CK na to pozwala (szablon `00039A34`).
4. **Zaplecze z modów**: jeśli Untethered lub AFT zawierają pakiety ogólnego użytku (Follow/Wait/Sandbox z parametrami), rozważyć zależność zamiast duplikowania — ale tylko po ocenie ryzyka (zależność od cudzego rekordu).
5. **RobCo Patcher** — czy konfiguracja potrafi dodać alias/pakiet/frakcję; w dokumentacji pakiety nie były potwierdzone.

## 5. Format wyniku (do wpisania w repo moda)

- Aneks do `docs/adr/0005-executing-actions.md` albo osobny `docs/PACKAGE_RESEARCH.md`.
- Tabela: kandydat (EDID + `Plugin|LocalId`), szablon, parametryzowalność, kto przydziela, konflikty z modami z listy, dowód (plik/linia dumpu).
- Rozdział „Nie wiem": co jeszcze wymaga testu w grze (dane statyczne to nie dowód działania; zasada z AGENTS.md §2.5).
- Wyniki testów w grze dopisywać do `docs/EXPERIMENTS.md` z polem „profil modów" (patrz [integracja](NARRATIVECORE_INTEGRATION.md) §3.3).

## 6. Zasady

- Tylko odczyt: xEdit bez zapisu, bez zmian w `Data`; nowe artefakty poza repo gry.
- Bez zgadywania nazw plików ESP modów: ustalić w xEdit/MO2 po instalacji.
- Moda, którego nie ma zainstalowanego, nie da się zbadać w xEdit; jeśli brak, najpierw zapytać Ownera o instalację (kolejność z [README](../README.md)).
