# NarrativeCore a lista modów

Cel: pisać dalej NarrativeCore (`C:\Users\quite\CLionProjects\NarrativeCore-Fallout4`) tak, żeby od początku uwzględniał mody z tej listy i to, co one już robią.

**Źródło wiedzy o NarrativeCore:** `README.md`, `ROADMAP.md`, `HISTORY.md`, `docs/ARCHITECTURE.md`, `docs/adr/0005-executing-actions.md` (stan na 2026-10-24). Wnioski poniżej to **hipotezy do sprawdzenia**, nie zweryfikowane fakty: żaden z modów nie był tu uruchamiany ani otwierany w xEdit.

## 1. Czego dotyka NarrativeCore (wg repo)

| Kanał | Stan | Źródło |
|---|---|---|
| Plugin F4SE (DLL, Address Library, CommonLibF4) | działa, ładuje się w 1.11.240 | HISTORY, ENVIRONMENT |
| Sondy tylko do odczytu: pakiety, questy, osady, frakcje, aktorzy | działają | ENGINE_PROBE |
| Papyrus z pluginu (`Actor.PathToReference`, `EvaluatePackage`, `EnableAI`, `StopCombat`) | kanał działa; `EnableAI(false)` zatrzymuje NPC (sprawdzone w grze) | ADR-0005 |
| `PutCreatedPackage` / `SetRunOncePackage` z zewnątrz | **nie działa** (10 z 10 prób) | ADR-0005, „Flee key" |
| Wartości zachowania (`Confidence`, `Aggression`) | zdegradowane jako dźwignia retreat | ADR-0005 |
| Alias `Companion`/`ActiveCompanions` questa Followers `000289E4` do wykrycia towarzysza | używane (`adapter::IsCurrentCompanion`) | ADR-0005, HISTORY |
| Autorski plugin z pakietami (quest + reference collection alias) | plan, nietestowany | ADR-0005 |
| System Two: proces Pythona + LLM przez IPC | plan (Stage 3–4) | ARCHITECTURE |

## 2. Macierz: mod × kanał

Znaczniki: 🟢 brak styku, 🟡 sprawdzić, 🔴 ryzyko kolizji, 💡 szansa.

### Twoje wybory (⭐)

| Mod | Kanały | Ocena | Co zrobić |
|---|---|---|---|
| Everyone's Best Friend | alias towarzysza, quest Followers | 🔴 | W xEdit sprawdzić, czy EBF edytuje quest `000289E4`/aliasy. Zmienić `IsCurrentCompanion` tak, by zwracał **zbiór** towarzyszy; dodać test jednostkowy „pies + człowiek" |
| Pip-Boy Flashlight (akkalat85) | percepcja NPC (światło gracza) | 🟡 | Nie zakładać stałych warunków w heurystyce „widzi"; logować, czy latarka jest włączona w sondzie decyzji |
| True Sleep – F4SE | drugi plugin F4SE, sen | 🟡 | Po instalacji sprawdzić `f4se.log` (oba pluginy się ładują) i czy dotyka pakietów snu NPC; opis moda do uzupełnienia |
| Lowered Weapons | stan „broń dobyta" gracza | 🟡 | Nie używać „broń dobyta" jako sygnału dla NPC bez testu |
| Armorsmith Extended + AWKCR | ekwipunek, słowa kluczowe | 🟡/💡 | Słowa kluczowe jako klasyfikacja ekwipunku w modelu aktora; sprawdzić wpływ na outfity towarzyszy |
| True Storms | pogoda | 🟢/💡 | Aktualna pogoda jako „fakt świata" w zdarzeniach |
| Full Dialogue Interface | UI dialogów | 🟢/💡 | Przyszłe linie z System Two wyświetlą się w pełnej formie |
| Reverb and Ambiance Overhaul | audio | 🟢 | — |

### Kategorie, które nie są Twoim wyborem, ale warto je mieć na oku

| Mod | Styk | Ocena | Co zrobić |
|---|---|---|---|
| real.AI + Untethered (Thumblesteen) | ogólne AI; Untethered zmienia dane pakietów | 🔴 | Testować NarrativeCore bez nich i z nimi; w xEdit zobaczyć konflikty na `PACK` i `CSTY` |
| AI o14 (107069) | decyzje w walce, „retreat" | 🔴 | Nakłada się na naszą akcję `Retreat`; wybrać jedno z real.AI/o14 |
| AFT i podobne | sterowanie towarzyszami | 🔴 | Ustalić politykę własności (patrz §3.2) |
| Sim Settlements 2, Workshop Framework, Better Settlers | osadnicy i ich pakiety | 🔴/🟡 | Aktorzy workshopowi poza zakresem (już w regułach E1) |
| NPCs Travel | wielu aktorów Travel | 🔴 | Test obciążenia i wykluczeń |
| Mantella (FO4) | zewnętrzny proces LLM + głos NPC | 🟡/💡 | Konkurencja o model/porty; ewentualny most w przyszłości |
| RobCo Patcher | dane bez ESP | 💡 | Możliwy sposób dodawania słów kluczowych/frakcji aktorom; wsparcie dla pakietów niepotwierdzone |
| MCM, HUDFramework, Companion Status Enhanced, Visible Companion Affinity | UI i dane | 💡 | Patrz §3.5 |
| Addictol | crashfix w tym samym procesie | 🟡 | Sprawdzić, czy nie hookuje tych samych miejsc; użyć logów crashy |

## 3. Zalecenia do dalszego pisania

### 3.1 Warstwa wykrywania zgodności (compat)

Przy starcie (`kDataLoaded`) plugin wypisuje do logu listę załadowanych pluginów ESM/ESP/ESL i wykrytych pluginów F4SE, wraz z flagami znanych modów (po nazwie pliku, ustalonej w xEdit/MO2 — **nie zgadywać nazw**). Wynik: linie `COMPAT ...` w logu i prosty plik konfiguracyjny z polityką na mod („oddaj" / „współistnieje"). Koszt niski, a daje podstawę do porównywania wyników eksperymentów między profilami.

### 3.2 Zasada własności i „najpierw odczyt"

Rozszerzenie reguły 4 z ADR-0005 (każda zmiana odwracalna): przed zapisem wartości aktora porównaj ją z wartością bazową; jeśli różni się, bo zmienił ją inny mod, **nie nadpisuj** i zaloguj. Dla towarzyszy ustalić na piśmie, kto steruje: przy AFT/Follower Overhaul — oni, NarrativeCore tylko obserwuje.

### 3.3 Eksperymenty w dwóch profilach

Bateria z `docs/EXPERIMENTS.md` powinna być powtarzalna w:
1. **profil „czysty"**: gra + F4SE + Address Library + nasz plugin;
2. **profil „docelowy"**: pełna lista z tego repo.

Do każdego uruchomienia w EXPERIMENTS.md dopisać pole „profil modów". W MO2 to dwa profile; wnioski o `Confidence` i `PutCreatedPackage` mają sens tylko z podaniem profilu.

### 3.4 Pakiety: autorski plugin zamiast wstrzykiwania

ADR-0005 wskazuje jedyną niewykluczoną drogę dla pakietów: pakiet przypisany przez quest/alias, a nie `PutCreatedPackage` z zewnątrz. Wskazówki z listy:
- Zanim powstanie plugin, w xEdit przejrzeć, które mody z listy edytują listy pakietów tych samych NPC (Untethered, Better Settlers, NPCs Travel) — to tam będą konflikty.
- Plugin oznaczyć jako ESL (lekki) i umieścić po modach AI; unikać edycji rekordów vanilla NPC (aliasy i frakcje zamiast przepisywania rekordów).
- RobCo Patcher sprawdzić jako sposób na dodanie słowa kluczowego/frakcji „zarządzany przez NarrativeCore" bez edycji rekordów; czy obsługuje pakiety — niepotwierdzone.

### 3.5 Integracja z istniejącymi modami (co można wykorzystać)

| Zasób | Użycie |
|---|---|
| MCM | Konfiguracja zamiast `narrativecore_*.txt` w `Documents\My Games` (kill switch, F7/F8) |
| HUDFramework / Companion Status Enhanced | Diagnostyka decyzji i nastroju w grze (Stage 5) |
| Visible Companion Affinity | Wartość relacji jako fakt dla System Two |
| AWKCR | Klasyfikacja ekwipunku w modelu aktora |
| Better Console | Szybkie ustalanie `Plugin\|LocalId` aktora do logów |
| Pogoda (True Storms) i pory dnia | Fakty świata w zdarzeniach |
| Full Dialogue Interface | Wyświetlanie dłuższych linii z System Two |

Fakty powinny wejść do modelu danych jako **obserwacje** (rozdział „Data model" w ARCHITECTURE.md), nie jako prawda o stanie silnika.

### 3.6 Współistnienie pluginów F4SE

Co najmniej dwa pluginy F4SE (nasz + True Sleep) i Addictol w jednym procesie. Nasz plugin używa zdarzeń i Papyrus, więc ryzyko hooków na tych samych adresach jest małe, ale trzeba to sprawdzić logami po instalacji. Buffout 4 nie jest zgodny z 1.11.x, nie łączyć z Addictolem.

### 3.7 Rozbieżność celów z Mantella

Oba projekty chcą dać NPC „pamięć i głos". Zalecenie: trzymać NarrativeCore przy zachowaniu i pamięci, a decyzję o integracji z Mantella odłożyć na po Stage 5. Uwaga praktyczna: lokalny LLM (np. Ollama) współdzielony z Mantella będzie wąskim gardłem, a jest to ta sama klasa kosztu, którą roadmapa ma mierzyć (profil kosztu System Two).

## 4. Kolejność prac (propozycja)

1. **Natychmiast**: w xEdit sprawdzić EBF vs quest Followers; poprawić `IsCurrentCompanion` na zbiór.
2. Warstwa `COMPAT` w logu (§3.1).
3. Dodać pole „profil modów" do `docs/EXPERIMENTS.md` i powtórzyć baterię na profilu docelowym (§3.3).
4. Decyzja: real.AI czy o14 (albo żaden) i czy AFT w ogóle ma być na liście.
5. Autorski plugin z aliasem (Stage 5/6), z oceną konfliktów w xEdit (§3.4).
6. MCM + HUD dla diagnostyki (§3.5).

## 5. Czego nie wiem

- Czy EBF faktycznie modyfikuje quest Followers.
- Które z modów AI zmieniają `Confidence`/`Aggression` lub style walki.
- Czy True Sleep dotyka harmonogramów NPC.
- Zgodność większości modów z runtime 1.11.240 (sprawdzać zakładkę Files).
- Nazwy plików ESP/ESM większości modów (do ustalenia przy instalacji).
