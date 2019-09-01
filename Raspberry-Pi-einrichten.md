# Raspbian installieren
Raspbian Jessie Lite [runterladen](https://downloads.raspberrypi.org/raspbian_lite_latest)

[MacOS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)
[Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)

# System konfigurieren
Pi an Monitor und Tastatur anschliessen.

## Passwort ändern
```
$ passwd
```

## SSH aktivieren und Hostname ändern

`sudo raspi-config` eingeben

`Interfacing Options -> SSH -> Yes`

`Hostname` auswählen und `MIMR_[Instrumentenname]` eingeben

[Quelle](https://www.raspberrypi.org/documentation/remote-access/ssh/)

## git installieren
```
$ sudo apt-get update 
$ sudo apt-get install git
```

## avahi-client installieren
```
$ sudo apt-get install libavahi-client-dev
```



## MIMR und Raveloxmidi installieren

PySerial nachladen und MIMR von GitHub holen:
```
$ sudo apt-get install python-pip
$ sudo pip install pyserial
$ git clone https://github.com/KAZOOSH/MIMR
```

raveloxmidi herunterladen und ausführbar machen. Diese Variante beschreibt die Benutzung der vorkompilierten Version.
[Hier](https://github.com/KAZOOSH/pimidi#compile-instructions) nachschauen, um selbst zu kompilieren.
```
$ sudo wget https://github.com/KAZOOSH/MIMR/releases/download/ravelox/raveloxmidi
$ sudo chmod +x raveloxmidi
```


## Instrument einrichten

Python-Skript des gewünschten Instruments verlinken:
```
$ ln -s MIMR/instruments/[instrument]/python/[instrument].py instrument.py
```

Name des Instruments für raveloxmidi konfigurieren:
```
$ echo 'service.name = MIMR_[instrument]' > raveloxmidi.config
```


## Autostart einrichten

`rc.local` editieren

```
$ sudo nano /etc/rc.local
```

Vor `exit 0` Software starten lassen

```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

/home/pi/raveloxmidi -c /home/pi/raveloxmidi.config

sleep 3
python /home/pi/instrument.py >/dev/null

exit 0
```


## Feste IP-Adresse vergeben

```
$ sudo nano /etc/network/interfaces
```

```
auto eth0
allow-hotplug eth0
iface eth0 inet static
address 192.168.1.[instrument]
netmask 255.255.255.0
```

## DHCP deinstallieren

Das Vergeben einer festen IP hindert den DHCP-Client nicht daran, sich eine weitere abzuholen. Damit der Pi wirklich nur unter der oben definierten Adresse erreichbar ist, kann der Client `dhcpcd5` samt Konfigurationsdateien entfernt werden. Das nicht benötigte Paket `raspberrypi-net-mods` wird dabei nach Nachfrage auch entfernt.

```
$ sudo apt-get purge dhcpcd5
```