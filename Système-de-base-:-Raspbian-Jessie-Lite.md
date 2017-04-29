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