Die Wiki für den technischen Teil von MIMR.

# Verbindung Pi <-> Ableton
Wir nehmen das gute alte MIDI und verbinden alles per LAN über das rtp-MIDI Protokoll.

## Windows
[RTP MIDI von Tobias Erichsen](http://www.tobias-erichsen.de/software.html) 

## Raspberry PI / Raspbian
[Kurzanleitung](https://github.com/KAZOOSH/MIMR/wiki/Raspberry-Pi-Kurzanleitung)

[ausführliche Anleitung](https://github.com/KAZOOSH/MIMR/wiki/Raspberry-Pi-einrichten-mit-kompilieren)

## MacOS
im System integriert ;)

[Aufbau der Verbindung von Ableton und Netzwerk MIDI](https://help.ableton.com/hc/en-us/articles/209071169-Synchronizing-Live-and-sending-MIDI-messages-over-network)

## Weitere Informationen
[https://en.wikipedia.org/wiki/RTP-MIDI](https://en.wikipedia.org/wiki/RTP-MIDI)

[http://www.cauldronmidi.org/index.php/forum/net-pd/5-rtp-midi-support](http://www.cauldronmidi.org/index.php/forum/net-pd/5-rtp-midi-support)

## RTP-MIDI-Paketstruktur

- UDP-Paket
- RTP-Block beginnt bei Byte 42
- RTP-MIDI-Block (mit relevanten Daten) beginnt bei Byte 55