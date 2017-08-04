# Raspbian installieren
Raspbian Jessie Lite [runterladen](https://downloads.raspberrypi.org/raspbian_lite_latest)

[MacOS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

# System konfigurieren
Pi an Monitor und Tastatur anschliessen.

### Passwort ändern
```
passwd
```

### SSH aktivieren und Hostname ändern
[link](https://www.raspberrypi.org/documentation/remote-access/ssh/)

`sudo raspi-config` eingeben

`Interfacing Options -> SSH -> Yes`

`Hostname` auswählen und `MIMR_[Instrumentenname]` eingeben

### git installieren
```
sudo apt-get update 
sudo apt-get install git
```

### avahi-client installieren
```
sudo apt-get install libavahi-client-dev
```

# MIMR installieren

### git repository klonen
```
git clone --recursive https://github.com/KAZOOSH/MIMR
```



### ravelox midi kompilieren
automake installieren
```
sudo apt-get install automake
```
ravelox midi kompilieren
```
cd MIMR/pimidi/raveloxmidi
bash autogen.sh
./configure
make
```
config file erstellen
```
echo 'service.name = MIMR_[instrument]' > configRavelox
```
starten
```
./src/raveloxmidi -c configRavelox
```
### ravelox midi kompilierte Version benutzen
https://github.com/KAZOOSH/MIMR/releases/download/ravelox/raveloxmidi

### Python dependencies installieren
```
sudo apt-get install python-pip
sudo pip install pyserial
```


# Autostart einrichten

ravelox midi in Autostart installieren
```
cd /usr/local/bin
wget https://github.com/KAZOOSH/MIMR/releases/download/ravelox/raveloxmidi
sudo chmod +x raveloxmidi
echo 'service.name = MIMR_[instrument]' > ~/configRavelox
sudo mv ~/config /usr/local/bin
```

Python Skripte in Autostart Ordner kopieren
```
cd /usr/local/bin
sudo mkdir MIMR
sudo cp -R /home/pi/MIMR/instruments/* /usr/local/bin/MIMR
```

`rc.local` editieren

```
sudo nano /etc/rc.local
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

printf "starting ravelox midi"  
/usr/local/bin/raveloxmidi -c /usr/local/bin/configRavelox &    # start raveloxmidi  

printf "starting instrument"
python /usr/local/bin/MIMR/[instrument]/Python/[instrument].py    # start Instrument
  
exit 0

# feste IP-Adresse vergeben

```
sudo nano /etc/network/interfaces
```

```
iface eth0 inet static
address 192.168.1.[instrument]
netmask 255.255.0.0
broadcast 172.20.1.255
```
