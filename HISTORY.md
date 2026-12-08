# HISTORY.md — F4ModList

Historia projektu: co zrobiono, jakie decyzje zapadły i co dalej. Najnowsze wpisy na górze.

## Gdzie jesteśmy

**Faza:** pierwsza wersja listy (17 kategorii) i analiza współpracy z NarrativeCore.

**Zrobione:** struktura repo, 17 plików kategorii, README z indeksem i legendą, dokument integracji z NarrativeCore.

**Niezweryfikowane:** wersje i daty modów, zgodność z Fallout 4 1.11.240, treść niektórych modów. Powody w „Ograniczenia" poniżej.

## Cel

Lista modów, z którymi Owner chce grać po ukończeniu własnego moda (NarrativeCore, `C:\Users\quite\CLionProjects\NarrativeCore-Fallout4`). Priorytet: **immersja**. Dodatkowo: wiedzieć, jak pisać NarrativeCore, żeby brał pod uwagę mody, z którymi ma współistnieć.

## Decyzje

| # | Decyzja | Dlaczego |
|---|---|---|
| D1 | Jeden plik `.md` na kategorię w `categories/` | Wymaganie Ownera |
| D2 | Dokumenty po polsku | Owner pisze po polsku; repo moda ma politykę angielską, ale to inne repo |
| D3 | Wybory Ownera oznaczone ⭐ i traktowane jako baza | Dostarczył 9 modów (patrz niżej) |
| D4 | Linki bezpośrednie tylko tam, gdzie ID pochodzi ze źródła; reszta to link wyszukiwania Nexusa | Nexus zwraca 403 przy pobieraniu stron, więc nie można było sprawdzić ID; nie zgadywałem numerów |
| D5 | Zgodność z NarrativeCore oceniana skalą 🟢🟡🔴💡 | Szybkie skanowanie tabel |
| D6 | Dodatkowy plik `docs/NARRATIVECORE_INTEGRATION.md` | Wymaganie „jak pisać dalej mod" nie mieści się w tabelach kategorii |

## Wybory Ownera (stan z 2026-10-24)

True Sleep – F4SE · AWKCR · True Storms – Wasteland Edition · Armorsmith Extended · Pip-Boy Flashlight (akkalat85) · Everyone's Best Friend · Full Dialogue Interface · Reverb and Ambiance Overhaul · Lowered Weapons.

## Dziennik

### 2026-10-24: start projektu

- Odnaleziono repo moda: `C:\Users\quite\CLionProjects\NarrativeCore-Fallout4` (F4SE plugin w C++, XMake, CommonLibF4; AI dwupoziomowe System One/System Two; stan: sondy, eksperymenty z pakietami i Papyrus; patrz jego `HISTORY.md`).
- Przeczytano jego README, ROADMAP, ARCHITECTURE, ENVIRONMENT, ADR-0005 i HISTORY. Nie skanowano reszty (zwłaszcza `ENGINE_PROBE.md`, `EXPERIMENTS.md` i kodu w `native/src`).
- Nexus Mods blokuje pobieranie stron (HTTP 403). Dane pochodzą z wyszukiwarki i zbiorczych list: PCGamesN, How To Video Game (100 modów z ID i autorami), strony z wyników wyszukiwania.
- Powstały: 17 plików kategorii, README, dokument integracji, ten plik.
- Najważniejsze znalezisko: Everyone's Best Friend (wybór Ownera) może kolidować z założeniem NarrativeCore o jednym towarzyszu (alias `Companion`). Do sprawdzenia w xEdit.

## Ograniczenia

- Nie otwierałem stron modów; opisy są z list trzecich i mogą być nieaktualne. Daty (np. True Storms 27.09.2026) pochodzą z tabeli Ownera.
- Nie sprawdzano zgodności z runtime 1.11.240 poza uwagami z wyszukiwania.
- Brak potwierdzonych popularnych pakietów animacji NPC; kategoria Animacje jest krótka.
- Nie zweryfikowano, które mody AI zmieniają wartości `Confidence`/`Aggression`.

## Następne kroki

1. Owner przegląda listy, odrzuca/akceptuje, zaznacza własne dodatki.
2. Weryfikacja ID i wersji na Nexusie (przeglądarką; ręcznie lub przez Claude in Chrome).
3. W xEdit: EBF vs Followers; konflikty `PACK` z modami AI (patrz dokument integracji §4).
4. Zawężenie listy do końcowej, np. `LOADORDER.md` (kolejność ładowania) — dopiero po decyzjach z punktu 1.

## 2026-12-08: reset lokalnej gry i start MODPACK.md

- Odłączono NarrativeCore od gry. Przeniesione (nie skasowane) do `C:\Users\quite\Documents\NarrativeCore_detached_20261208`: `narrativecore.dll`, `Fallout1Mod.esp` (praca z Creation Kit) wraz z kopiami `Backup\Fallout1Mod.esp.*.bak`, logi `narrativecore*` z `Documents\My Games\Fallout4\F4SE`, oryginalny `Plugins.txt`.
- `Plugins.txt` wyczyszczony (czysta gra). F4SE i Address Library zostały.
- Zostawione celowo: zapisy (`Saves`, `Saves_NarrativeCore_backup_20261018`). Usunięto stare backupy `Plugins.txt.bak*` i `Fallout4Prefs.ini.bak-narrativecore`.
- Założono [MODPACK.md](MODPACK.md) (lista faktycznie ładowanych modów, kategorie jak w README). Wypełniona kategoria 02.
- Klucz Nexus API w `.nexus_api_key` (poza gitem). Konto darmowe, bez Premium: API służy do weryfikacji wersji i dat, nie do pobierania plików. Kolumna „Wersja" w kategorii 02 uzupełniona z API; wszystkie 10 modów istnieje, wersje z 2025-12 do 2026-12.
- MO2 zainstalowany (portable, `C:\Modding\MO2`, profil Default). Address Library `.bin` przeniesione z folderu gry do `Documents\NarrativeCore_detached_20261208\AddressLibrary_from_game`; będzie instalowany przez MO2.
- 2026-12-08: w MO2 zainstalowane 8 modów z kat. 02 + Address Library + Dear Modding UI (status 📦, nietestowane w grze). Pominięte przez właściciela: This Made My Spline Stiff, Motion Vector Fixes. Doinstalowane DLC Workshop (01–03) w Steamie.
- 2026-12-08: test gry OK (f4se.log: Addictol, Dear Modding UI, Dialogue Freeze Fix, High FPS Physics Fix, Sprint Stuttering Fix loaded correctly), kat. 01 i 02 oznaczone ✅. Wypełniona kat. 03 (Gameplay) jako ☐.
