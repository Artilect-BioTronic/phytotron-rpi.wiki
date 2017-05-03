# Téléchargement 

* https://www.raspberrypi.org/downloads/raspbian/
* Raspbian Jessie Lite
* Release date : 2017-03-02

# Ecriture de l’image sur carte SD
Sous linux : https://www.raspberrypi.org/documentation/installation/installing-images/linux.md

# Activation de SSH
Comme il n’y a pas d’écran ni de clavier, il faut activter la connexion distante via SSH. Pour le faire, sur la carte SD qui vient d’être créée :
1. aller dans la partition ou le répertoire `/boot`
2. créer un fichier vide nommé `ssh`
3. au démérrage de la Raspberry, SSH est activé et le fichier « ssh » est supprimer automatiquement
Source : https://www.raspberrypi.org/documentation/remote-access/ssh/ paragraphe 3

# Premier démarrage

## La base
1. brancher la raspberry pi au réseau filaire avant de l’alimenter
2. se connecter à l’interface de son routeur et lister les périphérique réseau pour trouver l’adresse IP de la raspberry pi. A noter que le premier démarrage peut-être long (plusieurs minutes).
3. Une fois d’adresse IP trouver (chez moi 192.168.0.99 à remplacer par la votre), se connecter en SSH à la carte :
`ssh pi@192.168.0.99`
4. Le mot de passe par défaut : `raspberry`
5. Changer le mot de passe par défaut avec la commande : `passwd` . Répondre au trois questions : le mot de passe actuel (`raspberry`) puis deux fois le nouveau mot de passe (par ex :`biotronic`)
6. Optionnel :
  1. modifier le nom de la machine en changeant le contenu du fichier `/etc/hostname`
  2. modifier en conséquence la ligne commençant par 127.0.1.1 dans `/etc/hosts` 
  ou via l’utilitaire `raspi-config`

## Mise à jour du système :
    sudo apt-get update
    sudo apt-get dist-upgrade

Installation des premiers paquets
    sudo apt-get install git 

* git : pour récupérer le code nécessaire pour le phytotron depuis github

## Optionnel : mise en place d’une sauvegarde incrémentales

Pour utiliser un petit script maison qui monte le partage NFS et fait une sauvegarde incrémentale de l’intégralité du système (sauf quelques fichiers ou dossier spéciaux, temporaire ou inutile).

Installation des paquets nécessaires :
    sudo apt-get install rsync nfs-common
* rsync (optionnel) : pour les sauvegardes incrémentales (plus adaptées que GIT pour l’état de l’ensemble du système)
* nfs-common (optionnel) : pour monter des partages réseau NFS (chez moi pour les sauvegardes incrémentales)

Ensuite, pour le partage NFS, il faut lancer le service rpcbind qui n’est pas activé par défaut sur Raspbian Lite :
    sudo service rpcbind start		(pour le démarrer)
    sudo update-rc.d rpcbind enable	(pour que ce soit automatique au démarrage)

La première sauvegarde est longue, mais les suivantes beaucoup plus rapide.

Source : http://www.raspbian.org/RaspbianFAQ#How_do_I_mount_directories_from_other_Linux.2FUnix.2FBSD_servers.3F__How_do_I_mount_an_NFS_share.3F
## Configuration du réseau Ethernet
Besoin d’une adresse IP fixe. Deux fichiers à modifier :
* le classique : `/etc/network/interfaces`
* le client DHCP qui prend la main malgré la configuration ci-dessus : `/etc/dhcpcd.conf`

Source : https://www.jeffgeerling.com/blog/2016/setting-static-ip-address-raspbian-jessie-lite-on-raspberry-pi

# Ajout d'une horloge (optionnel)

La carte raspberry pi ne possède aucun moyen de garder une trace du temps qui passe une fois hors-tension. Raspbian est configuré d'origine pour aller chercher l'heure sur internet (via NTP), mais se pose alors le cas de l'absence d'internet.
Il faut alors ajouter une RTC pour _Real-Time Clock_ (horloge temps réel) qui est constitué de deux parties principales : une puce qui compte le temps (avec un cristal intégré ou externe) et une source d'alimentation indépendante (en général une pile bouton ou un supercondensateur).

Ici, je vais utiliser un petit module que j'ai en stock basé sur une puce DS3231 et un petit supercondensateur.

Installation des paquets nécessaires:

    sudo apt install python-smbus i2c-tools

Pour vérifier la détection de la puce RTC, la commande suivant doit retourner un tableau avec l'ID _68_ : 

    sudo i2cdetect -y 1
         0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
    00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
    10: -- -- -- -- -- -- -- -- -- -- -- -- 1c -- -- -- 
    20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    40: -- -- -- -- -- -- UU -- -- -- -- -- -- -- -- -- 
    50: -- -- -- -- -- -- -- -- -- -- -- -- 5c -- -- 5f 
    60: -- -- -- -- -- -- -- -- 68 -- 6a -- -- -- -- -- 
    70: -- -- -- -- -- -- -- --

Ensuite, on configure le tout:

    sudo nano /boot/config.txt

(voir le fichier dans le dépôt)

Après un redémarrage, la commande <code>i2C-detect</code> renvoie UU à la place de 68 signe que tout ce passe bien:

    sudo i2cdetect -y 1
         0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
    00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
    10: -- -- -- -- -- -- -- -- -- -- -- -- 1c -- -- -- 
    20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    40: -- -- -- -- -- -- UU -- -- -- -- -- -- -- -- -- 
    50: -- -- -- -- -- -- -- -- -- -- -- -- 5c -- -- 5f 
    60: -- -- -- -- -- -- -- -- UU -- 6a -- -- -- -- -- 
    70: -- -- -- -- -- -- -- --


On enlève la fausse horloge (en fait une horloge internet + compteur interne) et on ajoute la "vrai" horloge RTC:

    sudo apt-get -y remove fake-hwclock
    sudo update-rc.d -f fake-hwclock remove

Et on met enfin en place la vrai horloge RTC matérielle en éditant le fichier <code>/lib/udev/hwclock-set</code> pour commenter les trois lignes (en ajoutant # devant chaque ligne):

    if [ -e /run/systemd/system ] ; then
     exit 0
    fi

Enfin on peut mettre à jour l'heure de la RTC. Pour celà, il suffit de brancher la Raspberry Pi à internet, la laisser récupérer l'heure (on peut vérifier avec la commande <code>date</code>) ou la régler manuellement avec cette même commande <code>date --set=MA_DATE_ET_MON_HEURE</code>. Enfin, pour écrire la date du système dans la RTC:

    sudo hwclock -w

On peut enfin vérifier que l'heure de la RTC est bien réglée avec:

    sudo hwclock -D -r

Source: https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi?view=all