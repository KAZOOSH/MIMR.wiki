## [PlatformIO installieren](http://docs.platformio.org/en/latest/installation.html)

`sudo python -c "$(curl -fsSL https://raw.githubusercontent.com/platformio/platformio/develop/scripts/get-platformio.py)"`

## [Projekt einrichten](http://docs.platformio.org/en/latest/quickstart.html#quickstart)

`platformio init --board uno`

Boards mit `platformio boards` anzeigen lassen

Projektdateien in `src` kopieren

`platformio run` zum kompilieren/testen.

`platformio run --target upload` zum kompilieren und hochladen