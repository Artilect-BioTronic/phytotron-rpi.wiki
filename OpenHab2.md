# Installation
Il suffit de suivre la documentation :
1. D'abord : http://docs.openhab.org/installation/rasppi.html
  * à noter que j'ai suivi l'installation manuelle à la place de l'image Raspbian préconfiguré. C'est plus formateur et je n'avais pas envie de repartir sur un système vierge
2. la suite logique : http://docs.openhab.org/installation/linux.html
  1. J'ai aussi suivi leur conseil et installé la version Oracle de Java 8. La licence n'est pas libre mais OpenJDK pose de gros problèmes de performance sur Raspberry Pi (et plus généralement les plateforme sur processeur ARM):

    echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | sudo tee /etc/apt/sources.list.d/webupd8team-java.list
    echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | sudo tee -a /etc/apt/sources.list.d/webupd8team-java.list
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
    sudo apt-get install oracle-java8-set-default
  2. La suite en résumé: on ajoute le dépôt, on met à jour, on installe OpenHab2 (pas les addons, on verra au fur et à mesure) puis on lance le service en automatique au démarrage et un reboot pour la forme :

    wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add -
    echo 'deb http://dl.bintray.com/openhab/apt-repo2 stable main' | sudo tee /etc/apt/sources.list.d/openhab2.list
    sudo apt-get update
    sudo apt-get install openhab2
    sudo systemctl start openhab2.service
    sudo systemctl status openhab2.service
    sudo systemctl daemon-reload
    sudo systemctl enable openhab2.service
    sudo reboot
/!\ Ca peut-être long à la fin !

# Configuration
## Premier démarrage

1. on se connecte à l'interface OpenHab2 avec un navigateur. Si vous avez tout suivi jusqu'ici, l'adresse est http://192.168.0.99:8080
2. rebelote : on part sur une installation standard en suivant la doc : http://docs.openhab.org/tutorials/beginner/1sttimesetup.html
3. dans la PaperUI (interface d'administration), il va falloir installer quelques add-ons:
  * dans les bindings :
    * MQTT Binding : lien vers Mosquitto
    * NTP Binding : affichage de l'heure récupérée sur Internet
  * dans les Persistence :
    * MySQL Persistence : pour enregistrer toutes les données dans une base MySQL

## Persistance avec MySQL

Il est intéressant voire indispensable d'enresgitrer les données collecter pour un traitement ultérieur. Pour cette persistance des données on utilise une base de données [[MySQL]] installée sur le Raspberry Pi (voir la page dédiée à son installation et configuration : [[MySQL]]).

On édite d'abord le fichier du service <code>/etc/openhab2/services/mysql.cfg</code> (avec les paramètres utilisés lors de la création de la base [[MySQL]], puis les paramètres de la persistence proprement dites en créant un fichier dans <code>/etc/openhab2/persistence</code> (à venir...).