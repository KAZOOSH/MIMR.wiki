Die Wiki für den technischen Teil von MIMR.

# Verbindung Pi <-> Ableton
Wir nehmen das gute alte MIDI und verbinden alles per LAN.

Das rtp-MIDI Protokoll erfüllt diesen Zweck. In _MacOS_ ist es bereits integriert, für Linux scheint es eine Implementierung zu geben und für Windows eine Software.

## Windows
[RTP MIDI von Tobias Erichsen](http://www.tobias-erichsen.de/software.html) 

## Raspberry PI / Raspbian
[github.com/ravelox/pimidi](https://github.com/ravelox/pimidi)

### Installation
[Anleitung](https://github.com/ravelox/pimidi/blob/master/raveloxmidi/INSTALL)

Falls der AVAHI client fehlt, folgendes Package installieren
`sudo apt-get install libavahi-client-dev`

## MacOS
im System integriert ;)

## Weitere Informationen
[https://en.wikipedia.org/wiki/RTP-MIDI](https://en.wikipedia.org/wiki/RTP-MIDI)

[http://www.cauldronmidi.org/index.php/forum/net-pd/5-rtp-midi-support](http://www.cauldronmidi.org/index.php/forum/net-pd/5-rtp-midi-support)



