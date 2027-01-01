# MiniRage

*[English below](#english)*

Gra z widokiem z góry: chodzisz, pływasz, jeździsz i walczysz w mieście wzorowanym na wrocławskim Nadodrzu i Ołbinie, pełnym przechodniów, aut i tramwajów.
To przeróbka mojej własnej gry, zrobionej około 2010 roku w The Games Factory 2. Nie ma jeszcze dźwięku.

Pobierz najnowszą wersję: **[Releases](https://github.com/shian1000/MiniRage-releases/releases/latest)**. W tym repozytorium są tylko gotowe wersje gry, bez kodu.

## Steam Deck i Linux

Potrzebny jest 64-bitowy Linux (x86_64).

**Z instalatorem**, który dodaje grę do biblioteki Steama razem z okładką:

1. Na Steam Decku przejdź do trybu pulpitu.
2. Pobierz [MiniRage-installer.desktop](https://github.com/shian1000/MiniRage-releases/releases/latest/download/MiniRage-installer.desktop) i kliknij go dwa razy. Gdy system zapyta, pozwól go uruchomić.
3. Steam zamknie się na chwilę i włączy ponownie. MiniRage jest wtedy w bibliotece, także w trybie gry.

Gra trafia do `~/Games/MiniRage`. Usuwa ją „Odinstaluj MiniRage” w menu pulpitu; zapisy gry zostają. Jeśli plik nie chce się uruchomić, wpisz w Konsoli:

```bash
curl -fsSL https://github.com/shian1000/MiniRage-releases/releases/latest/download/install.sh | bash
```

**Bez instalatora:**

1. Na Steam Decku przejdź do trybu pulpitu.
2. Pobierz plik `…-linux-x86_64.tar.gz` i rozpakuj go. Powstanie folder `MiniRage`. Wszystko, co w nim jest, musi zostać razem.
3. Uruchom `launcher`. Jeśli nic się nie dzieje, zaznacz we właściwościach pliku, że można go uruchamiać.
4. Żeby grać w trybie gry na Steam Decku: w Steamie wybierz „Dodaj grę” → „Dodaj grę spoza Steam” i wskaż `launcher`.

Aktualizacja: `launcher` przy każdym starcie szuka nowej wersji, ściąga ją i od razu uruchamia grę. Przycisk B (albo Esc) to pomija. Folder z grą musi pozwalać na zapis.
Plik `minirage` uruchamia samą grę, bez szukania. Zapis gry jest osobno, w `~/.local/share/MiniRage/`.

## New Nintendo 3DS

Potrzebna jest konsola **New** 3DS, New 3DS XL albo New 2DS XL z Homebrew Launcherem. Na starszym 3DS-ie nikt gry nie sprawdzał.

1. Pobierz plik `…-new3ds.zip` i rozpakuj go.
2. Skopiuj `minirage.3dsx` do folderu `/3ds/` na karcie SD.
3. Uruchom grę z Homebrew Launchera.

Aktualizacja: podmień plik. Zapis gry jest na karcie, w `/3ds/MiniRage/`.

## Sterowanie

| | Klawiatura | Steam Deck | New 3DS |
|---|---|---|---|
| Ruch i skręcanie | strzałki | lewa gałka, krzyżak | Circle Pad, krzyżak |
| Auto, tramwaj, sklep, domofon, zdjęcie muralu | E | Y | X |
| Gaz | strzałka w górę | A, R2 | B, R |
| Hamulec i wsteczny | strzałka w dół | X, L2 | Y, L |
| Atak | spacja | B | A |
| Skok (pieszo) | lewy Shift | X, L2 | Y, L |
| Poprzednia / następna broń | Q / W | L1 / R1 | ZL / ZR |
| Mapa | M | View | zawsze na dolnym ekranie |
| Pauza | Esc | Start | START |

F11 przełącza pełny ekran. Zapis gry jest w menu pauzy. Nowsza wersja może nie wczytać starszego zapisu.

Plik `logs/pady.log` obok gry na Linuksie opisuje podłączone pady. Gra nie łączy się z siecią; `launcher` tylko sprawdza i ściąga wydania z GitHuba.

## English

A top-down city game: walk, swim, drive and fight in a city modelled on the Nadodrze and Ołbin districts of Wrocław, full of pedestrians, cars and trams.
It is a remake of my own game, made around 2010 in The Games Factory 2. The texts in the game are in Polish. There is no sound yet.

Download the newest version: **[Releases](https://github.com/shian1000/MiniRage-releases/releases/latest)**. This repository holds only builds, not the source.

### Steam Deck and Linux

You need a 64-bit Linux (x86_64).

**With the installer**, which adds the game with its cover to the library of Steam:

1. On the Steam Deck, switch to Desktop Mode.
2. Download [MiniRage-installer.desktop](https://github.com/shian1000/MiniRage-releases/releases/latest/download/MiniRage-installer.desktop) and double-click it. Allow running it when the system asks.
3. Steam closes for a moment and starts again. MiniRage is then in the library, in Gaming Mode too.

The game goes to `~/Games/MiniRage`. "Odinstaluj MiniRage" in the menu of the desktop removes it; saved games stay. The installer speaks Polish. If the file does not start, type in Konsole:

```bash
curl -fsSL https://github.com/shian1000/MiniRage-releases/releases/latest/download/install.sh | bash
```

**Without the installer:**

1. On the Steam Deck, switch to Desktop Mode.
2. Download `…-linux-x86_64.tar.gz` and unpack it. You get a folder `MiniRage`. Keep everything in it together.
3. Start `launcher`. If nothing happens, allow running it in the properties of the file.
4. To play in Gaming Mode: in Steam choose "Add a Game" → "Add a Non-Steam Game" and pick `launcher`.

Updates: at every start `launcher` looks for a newer version, downloads it and then starts the game. B (or Esc) skips that. The folder of the game has to be writable.
`minirage` starts the game alone, without looking. The saved game is elsewhere, in `~/.local/share/MiniRage/`.

### New Nintendo 3DS

You need a **New** 3DS, New 3DS XL or New 2DS XL with the Homebrew Launcher. Nobody has tried the game on an older 3DS.

1. Download `…-new3ds.zip` and unpack it.
2. Copy `minirage.3dsx` to the folder `/3ds/` on the SD card.
3. Start it from the Homebrew Launcher.

To update, replace the file. The saved game is on the card, in `/3ds/MiniRage/`.

### Controls

| | Keyboard | Steam Deck | New 3DS |
|---|---|---|---|
| Move and steer | arrows | left stick, D-pad | Circle Pad, D-pad |
| Car, tram, shop, intercom, photo of a mural | E | Y | X |
| Gas | up | A, R2 | B, R |
| Brake and reverse | down | X, L2 | Y, L |
| Attack | Space | B | A |
| Jump (on foot) | left Shift | X, L2 | Y, L |
| Previous / next weapon | Q / W | L1 / R1 | ZL / ZR |
| Map | M | View | always on the bottom screen |
| Pause | Esc | Start | START |

F11 switches fullscreen. Save the game in the pause menu. A newer version may not load an older saved game.

On Linux `logs/pady.log` beside the game describes the connected gamepads. The game does not use the network; `launcher` only looks for releases on GitHub and downloads them.

## Licencje / Licences

Dane miasta / data of the city: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL); GUGiK; Wroclaw Spatial Information System - www.geoportal.wroclaw.pl.
Biblioteki i czcionka / libraries and letters: `LICENCES.txt` w każdej paczce / in every package.

Gra jest hobbystyczna i nie ma związku z firmami i instytucjami, których nazwy się w niej pojawiają. / This is a hobby project, not connected with the companies and institutions named in it.
