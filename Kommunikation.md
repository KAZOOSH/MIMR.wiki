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
0  | Kurbel     | 14     | 
   |            | 15 -23 | frei 
1  | Kühler     | 24     | 
   |            | 25 -34 | frei 
2  | Theremin   | 35     | 
   |            | 36 -45 | frei 