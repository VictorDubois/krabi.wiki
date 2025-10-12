# Configuration Wifi
sudo vim /etc/netplan/50-cloud-init.yaml
```
network:
    version: 2
    wifis:
        renderer: networkd
        wlan0:
            access-points:
                Krabi_5G:
                    password: "MimiForeverPotagerSoon"
                KrabiPhone:
                    password: "MimiForeverPotagerSoon"
            dhcp4: true
            optional: true
```

# Configuration du CAN

[Inspiré de ce tuto CAN](https://forums.raspberrypi.com/viewtopic.php?t=353451)

Ajouter à /boot/firmware/config.txt : 
```
# CAN
dtoverlay=mcp2515-can0,oscillator=12000000,interrupt=25 # on a un quartz 12MHz
# dtoverlay=mcp2515-can0,oscillator=12000000,interrupt=25 # si on avait un quark 8MHz
dtoverlay=spi-bcm2835
```

Créer le fichier /etc/systemd/system/krabi-can.service
```
[Unit]
Description=CAN for the Krabi robot

[Service]
ExecStart=/usr/sbin/ip link set can0 up type can bitrate 500000

[Install]
WantedBy=multi-user.target
```

# Startup Scripts
Install scripts from this repo: https://github.com/VictorDubois/krabi-startscripts

Todo: commit systemd services

