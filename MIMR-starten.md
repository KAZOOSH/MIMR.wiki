### Geräte starten
* Stromschalter aktivieren

### Fußmatten kalibrieren
* roten Schalter drücken (siehe Bild)
![Schalter](http://85.214.219.44/owncloud/index.php/apps/gallery/ajax/image.php?file=049386a9cd04a7d01339b24629c35ccc%2F%2Fschalter.jpg)
* ca. 20 Sekunden warten bis rotes Licht aufhört mit blinken
* auf die rote Matte stellen und ca. 20 Sekunden warten
* für jedes Instrument wiederholen

### Visualisierungsrechner
* Verknüpfung rtp-midi starten
* Häkchen bei "mimr_intrumente" setzen (siehe Bild)
![rtp midi](http://85.214.219.44/owncloud/index.php/apps/gallery/ajax/image.php?file=049386a9cd04a7d01339b24629c35ccc%2F%2Frtp-midi.jpg) 
* Verknüpfung "visualisierung" starten
* Verknüpfung "monitor" starten

### Mac Netzwerk
* "cmd"+"Leertaste" drücken
* "midi" eingeben und "Audio Midi Setup auswählen
* unter "Fenster->MIDI Studio einblenden" wählen
![mac midi](http://85.214.219.44/owncloud/index.php/apps/gallery/ajax/image.php?file=049386a9cd04a7d01339b24629c35ccc%2F%2Fnetzwerk.jpg)

### Mac Ableton
* Ableton Studio starten (mit der Maus nach links und aufs Logo klicken)
* Einen der letzten Tracks laden
* Leertaste drücken
* prüfen ob Mikrofon aktiviert ist
![mikro](http://85.214.219.44/owncloud/index.php/apps/gallery/ajax/image.php?file=049386a9cd04a7d01339b24629c35ccc%2F%2Fmikro.jpg)
* Golden Box einstellen, Kanal mit Namen "external" oder so suchen und auf Kanal 65 den Wert
  * 127 bei Sannies Tracks schicken
  * 0 bei Jims Tracks schicken
![goldenbox](http://85.214.219.44/owncloud/index.php/apps/gallery/ajax/image.php?file=049386a9cd04a7d01339b24629c35ccc%2F%2FgoldenBox.jpg)

## Was machen wenn ein Instrument nicht geht

### ein Instrument liefert keine Werte
In den Midi-Einstelllungen prüfen ob der Mac mit "mimr_instrumente" verbunden ist

### Das Instrument reagiert nicht
* auf Instrument per ssh einloggen (ip-nummer siehe [https://github.com/KAZOOSH/MIMR/wiki/Kommunikation](Kommunikation))
  * mit "sudo reboot" Gerät neu starten
* wenn das nicht geht: Strom raus, Strom rein, Matte neu kalibrieren
