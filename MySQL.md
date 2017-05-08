# Installation
Installation d'un server MySQL 5.5 :
    sudo apt-get install mysql-server
A l'installation un mot de passe est demandé. Dans le cadre de cette documentation, j'indique : <code>biotronic</code> (à saisir 2 fois : une première puis une confirmation).

A la fin de l'installation, un petit test:

    pi@phytotron_rpi:~ $ mysql --user=root --password=biotronic
    Welcome to the MySQL monitor.  Commands end with ; or \g.
    Your MySQL connection id is 43
    Server version: 5.5.54-0+deb8u1 (Raspbian)
    
    Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.
    
    Oracle is a registered trademark of Oracle Corporation and/or its
    affiliates. Other names may be trademarks of their respective
    owners.
    
    Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
    
    mysql>

# Configuration de la base MySQL

Création de la base _openhab_ :
    
    mysql> CREATE DATABASE openhab;
    
Pour changer la base de données courante (sur laquelle on va appliquer les modifications) :
    
    mysql> USE openhab;
    
Création d'un nouvel utilisateur <code>phytotron</code> avec le mot de passe <code>biotronic</code> qui peut se connecter depuis _localhost_ avec tous les privilèges sur la base _openhab_ et ses sous-éléments:

    mysql> CREATE USER 'phytotron'@'localhost' IDENTIFIED BY 'biotronic';
    mysql> GRANT ALL PRIVILEGES ON openhab.* TO 'phytotron'@'localhost';
    mysql> FLUSH PRIVILEGES;

Et on quitte l'invite de MySQL:

    mysql> quit

**Egalemement** on peut utiliser un autre nom de base pour notre installation spécifique de phytotron: `OH_phytotron`. En effet cela permet d'utiliser openhab pour des montages différents.

Et on peut retourner finir de configurer [[OpenHab2]] pour configurer la persistance.