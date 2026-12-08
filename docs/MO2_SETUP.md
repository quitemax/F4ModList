# Setup Mod Organizer 2 pod Fallout 4

Stan (2026-12-08): MO2 zainstalowany jako instancja portable w `C:ModdingMO2` (profil `Default`), czysta gra 1.11.240, F4SE 0.7.9 w folderze gry, Address Library do zainstalowania przez MO2. Gra: `C:Program Files (x86)SteamsteamappsmmonFallout 4`.

## 1. Instalacja

1. `winget install ModOrganizer2.modorganizer` (albo instalator z GitHuba, `ModOrganizer2/modorganizer`). Opcjonalnie `winget install 7zip.7zip` (MO2 ma własny unpacker, ale 7-Zip się przydaje).
2. Zainstalować **poza** `Program Files` i poza folderem gry, np. `C:\Modding\MO2`. Foldery `mods` i `downloads` wylądują w instancji, więc wybrać dysk z miejscem (kilkadziesiąt GB).

## 2. Instancja

1. Pierwsze uruchomienie → **Create a new instance** → *Fallout 4* → ścieżka gry jak wyżej. Typ: **Global** lub **Portable**; do odtwarzania setupu gdzie indziej wygodniejszy jest **Portable** (wszystko w jednym folderze, łatwo skopiować).
2. Zalogować się do Nexusa w MO2 (Settings → Nexus) i włączyć obsługę linków `nxm://` ("Associate with Download with Manager" buttons). Wtedy przycisk „Mod Manager Download" na Nexusie wrzuca plik do MO2.
3. Utworzyć profil, np. `modpack`, z własnymi INI i zapisami (Profiles → *Use profile-specific Game INI Files* i *Local Saves*), żeby nie mieszać z czystym vanilla.

## 3. F4SE

- Pliki rdzenia (`f4se_loader.exe`, `f4se_1_11_240.dll`) zostają w folderze gry (już tam są).
- W MO2 dodać **executable**: `f4se_loader.exe` i **zawsze uruchamiać grę stąd**, nie z Steama ani z launchera.
- Pluginy F4SE (DLL z modów) instalują się już jako zwykłe mody w MO2 (`mods\<nazwa>\F4SE\Plugins`).
- Address Library: pliki `.bin` zostały usunięte z folderu gry (2026-12-08); instalować jako mod w MO2 (plik „All In One" 1.11.240).

## 4. Narzędzia

- **xEdit**: `C:\Users\quite\Tools\xEdit`; dodać jako executable w MO2 (`FO4Edit.exe`), inaczej nie zobaczy modów.
- **Creation Kit**: jak wyżej, jeśli wróci praca nad NarrativeCore.
- **LOOT** (opcjonalnie): sortowanie pluginów.

## 5. Zasady pracy z modpackiem

- Jedna instalacja = jeden folder w `mods`. Nazwa folderu `<Mod> <wersja>`.
- Kolejność w MO2 lewy panel (priorytet plików) i prawy panel (load order pluginów) = kolejność z [MODPACK.md](../MODPACK.md).
- Po każdej partii modów: uruchomić grę, sprawdzić brak crasha, dopiero potem ✅ w MODPACK.md.
- Backup do odtworzenia setupu: [MODPACK.md](../MODPACK.md) + folder profilu (`profiles\modpack`: `modlist.txt`, `plugins.txt`, INI).
