## Netzwerkadressen
Nr | Instrument | IP-Adresse  
---|------------|--------
1  | Kurbel     | 192.168.1.51      
2  | Kühler     | 192.168.1.52     
3  | Theremin   | 192.168.1.53
4  | Trichter   | 192.168.1.54
5  | Eieiei     | 192.168.1.55
6  | Golden Box | 192.168.1.56
7  | Bassfahrer | 192.168.1.57
8  | Fön        | 192.168.1.58

## Raspberry MIDI -> Ableton
Alle Instrumente sind Controller.

Nr |Instrument  | Eigenschaft         | Werte | Kanal | Note/Controller 
---|------------|---------------------|-------|-------|----------------
1  | Kurbel     | inaktiv/aktiv       | 0/127 | 1     | CC0     
1  | Kurbel     | Drehgeschwindigkeit | 0-127 | 1     | CC1
2  | Kühler     | inaktiv/aktiv       | 0/127 | 2     | CC0       
2  | Kühler     | Kontakt 1           | 0/127 | 2     | CC1     
2  | Kühler     | Kontakt 2           | 0/127 | 2     | CC2   
2  | Kühler     | Kontakt 3           | 0/127 | 2     | CC3   
2  | Kühler     | Kontakt 4           | 0/127 | 2     | CC4
2  | Kühler     | Kontakt 5           | 0/127 | 2     | CC5
3  | Theremin   | inaktiv/aktiv       | 0/127 | 3     | CC0
3  | Theremin   | Entfernung          | 0-127 | 3     | CC1
4  | Trichter   | inaktiv/aktiv       | 0/127 | 4     | CC0   
4  | Trichter   | Position            | 0-127 | 4     | CC1
5  | Eieiei     | inaktiv/aktiv       | 0/127 | 5     | CC0 
5  | Eieiei     | Membran-Tiefe       | 0-127 | 5     | CC1    
6  | Golden Box | inaktiv/aktiv       | 0/127 | 6     | CC0
6  | Golden Box | 12 Stufen (Modus1)  | 0-127 | 6     | CC1
6  | Golden Box | Stufe 1   (Modus2)  | 0/127 | 6     | CC2
6  | Golden Box | Stufe x   (Modus2)  | 0/127 | 6     | CC(1 + x)
7  | Bassfahrer | inaktiv/aktiv       | 0/127 | 7     | CC0
7  | Bassfahrer | Expanderposition    | 0-127 | 7     | CC1
8  | Fön        | inaktiv/aktiv       | 0/127 | 8     | CC0
8  | Fön        | rote Taste          | 0/127 | 8     | CC1
8  | Fön        | orange Taste        | 0/127 | 8     | CC2
8  | Fön        | weiße Taste         | 0/127 | 8     | CC3
8  | Fön        | Potentiometer       | 0-127 | 8     | CC4

## Ableton MIDI -> Raspberry MIDI

### An-Aus
Byte 1 | Byte 2 | Byte 3  
---|------------|--------
90  | ID instrument  | 0 - Instrument ausschalten
90  | ID instrument  | 1 - Instrument anschalten

### Controller Nachrichten - Steuerung 

```176:Kanal:Wert:Byte4```

Nr | Instrument | Kanal  | Bedeutung
---|------------|--------|----------
1  | Kurbel     | 14     | Intensität
1  | Kurbel     | 15     | Hue - Wert 
1  | Kurbel     | 16     | Saturation - Wert 
1  | Kurbel     | 17 -23 | frei 
2  | Kühler     | 24     | Intensität
2  | Kühler     | 25     | Hue - Wert 
2  | Kühler     | 26     | Saturation - Wert 
2  | Kühler     | 27 -33 | frei 
3  | Theremin   | 34     | Moduswahl 0-Automatik 1-Manuell
3  | Theremin   | 35     | Hue
3  | Theremin   | 36     | Saturation
3  | Theremin   | 37     | Brightness (nur Manuell Modus)
3  | Theremin   | 38 -43 | frei 
4  | Trichter   | 44     | Intensität
4  | Trichter   | 45     | HueMin
4  | Trichter   | 46     | HueMax
4  | Trichter   | 47 -53 | frei 
5  | Eieiei     | 54     | Intensität
5  | Eieiei     | 55 -63 | frei 
6  | Golden Box | 64     | Brightness
6  | Golden Box | 65     | Moduswahl 0 - Modus 1, 127 - Modus 2 
6  | Golden Box | 66 -63 | frei 
7  | Bassfahrer | 64 -73 | frei 
8  | Fön        | 74     | Intensität
8  | Fön        | 75 -83 | frei