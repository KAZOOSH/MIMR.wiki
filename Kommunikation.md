## Netzwerkadressen
Nr | Instrument | IP-Adresse  
---|------------|--------
0  | Kurbel     | 192.168.1.50      
1  | Kühler     | 192.168.1.51     
2  | Theremin   | 192.168.1.52
3  | Trichter   | 192.168.1.53
4  | Eieiei     | 192.168.1.54
5  | Bassfahrer | 192.168.1.55

## Raspberry MIDI -> Ableton
Alle Instrumente sind Controller.

Nr |Instrument | Eigenschaft         | Werte | Kanal | Note/Controller 
---|-----------|---------------------|-------|-------|----------------
0  | Kurbel    | Drehgeschwindigkeit | 0-127 | 1     | CC0     
1  | Kühler    | Kontakt 1           | 0/127 | 2     | CC0     
   | Kühler    | Kontakt 2           | 0/127 | 2     | CC1   
   | Kühler    | Kontakt 3           | 0/127 | 2     | CC2   
   | Kühler    | Kontakt 4           | 0/127 | 2     | CC3
   | Kühler    | Kontakt 5           | 0/127 | 2     | CC3
2  | Theremin  | Entfernung          | 0-5   | 3     | CC0   
3  | Trichter  | Position            | 0-127 | 4     | CC0    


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
0  | Kurbel     | 14     | Moduswahl 0-Automatik 1-Farbwahl 2-Manuell
0  |            | 15     | Hue - Wert 
0  |            | 16     | Saturation - Wert 
0  |            | 17     | Value - Wert (nur Manuell Modus)
0  |            | 18 -23 | frei 
1  | Kühler     | 24     | 
   |            | 25 -33 | frei 
2  | Theremin   | 34     | 
   |            | 35 -43 | frei 
3  | Trichter   | 44     | Moduswahl 0-Automatik 1-Manuell
   |            | 45     | HueMin
   |            | 46     | HueMax
   |            | 47     | Brightness (nur Manuell Modus)
   |            | 48 -53 | frei 
4  | Eieiei     | 54     | 
   |            | 55 -63 | frei 
5  | Bassfahrer | 64     | 
   |            | 65 -63 | frei 