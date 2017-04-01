Source : une bonne partie de ce tuto : https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/overview 

# Préparation de la clef Wifi
Si la raspberry ne dispose pas déjà d’une carte Wifi intégrée (Raspberry Pi 3 et ZeroW), brancher une clef USB Wifi, de préférence système éteint (évite une éventuelle surcharge sur l’alimentation et il y a de meilleures de bonne détection).

Apparemment toute les clefs Wifi ne sont pas forcément compatible avec un mode Point d’accès.

Après le démarrage, une carte réseau `wlan0` doit apparaître:

    pi@phytotron_rpi:~ $ ifconfig -a
    eth0      Link encap:Ethernet  HWaddr b8:27:eb:d2:8a:6a  
              inet adr:192.168.0.99  Bcast:192.168.0.255  Masque:255.255.255.0
              adr inet6: fe80::a2a:7ecd:3e6c:e4bb/64 Scope:Lien
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
              RX packets:6440 errors:0 dropped:0 overruns:0 frame:0
              TX packets:1839 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 lg file transmission:1000 
              RX bytes:429773 (419.7 KiB)  TX bytes:132188 (129.0 KiB)
    
    lo        Link encap:Boucle locale  
              inet adr:127.0.0.1  Masque:255.0.0.0
              adr inet6: ::1/128 Scope:Hôte
              UP LOOPBACK RUNNING  MTU:65536  Metric:1
              RX packets:1096 errors:0 dropped:0 overruns:0 frame:0
              TX packets:1096 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 lg file transmission:1 
              RX bytes:83296 (81.3 KiB)  TX bytes:83296 (81.3 KiB)
    
    wlan0     Link encap:Ethernet  HWaddr 3c:33:00:50:00:0f  
              inet adr:192.168.2.1  Bcast:192.168.2.255  Masque:255.255.255.0
              adr inet6: fe80::f3f1:7320:c282:1971/64 Scope:Lien
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
              RX packets:9098 errors:0 dropped:0 overruns:0 frame:0
              TX packets:4393 errors:0 dropped:1099 overruns:0 carrier:0
              collisions:0 lg file transmission:1000 
              RX bytes:0 (0.0 B)  TX bytes:709762 (693.1 KiB)

# Configuration
## Installation des logiciel

Installation des logiciels nécessaires (point d’accès, serveur DHCP pour fournir des IP et un gestionnaire pour le pare-feu iptable) :
    sudo apt-get install hostapd isc-dhcp-server iptables-persistent

## Configuration du serveur DHCP

1. Éditer le fichier `/etc/dhcp/dhcpd.conf` (ne pas confondre avec `/etc/dhcpcd.conf` qui le fichier de configuration du client DHCP) et `/etc/default/isc-dhcp-server`. Voir fichiers sur le dépôt.
2. Ici, le réseau servi par la raspberry pi sera `192.168.2.* / 255.255.255.0`

## Configuration du réseau Wifi

1. Par sécurité, couper l’éventuel connexion Wifi : 
    `sudo ifdown wlan0`
2. De nouveau, il y a des modifications dans `/etc/network/interfaces`
3. Puis, relancer le wifi : 
    `sudo ifconfig wlan0 192.168.2.1`

## Point d’accès proprement dit

Viens la configuration du point d’accès avec la création du fichier `/etc/hostapd/hostapd.conf` puis la modification du fichier `/etc/init.d/hostapd.conf`, uniquement pour indiquer le fichier de configuration précédemment créé :

     DAEMON_CONF=
devient

     DAEMON_CONF=/etc/hostapd/hostapd.conf

Et on s’arrête là par rapport au tuto d’Adafruit : le but n’est pas de permettre l’accès à tout internet depuis ce réseau Wifi, mais uniquement d’accéder en Wifi à la machine elle-même. On ne touche donc pas à iptable (pour l’instant au moins).

On finit par démarrer un coup à la main ce nouveau point d’accès :

    sudo hostapd /etc/hostapd/hostapd.conf

et on se connecte dessus avec une autre machine (ou son smartphone) pour voir si tout ce passe bien. Normalement, ça se connecte au Wifi mais échoue finalement : le serveur DHCP n’est pas encore démarrer et il n’y a rien pour attribuer une adresse IP.

Avec le fichier de configuration fourni, les paramètres du wifi sont :
* SSID :	phytotron_AP
* clé WPA :	biotronic

Enfin, on démarre l’ensemble des services et on s’assure qu’ils démarrent automatiquement au boot :

    sudo service hostapd start
    sudo service isc-dhcp-server start 
    sudo update-rc.d hostapd enable
    sudo update-rc.d isc-dhcp-server enable 
