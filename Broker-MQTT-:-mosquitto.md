# Installation

    sudo apt-get install mosquitto mosquitto-clients

Le service est lancé automatiquement au démarrage avec une configuration par défaut.

# Configuration

Tout se passe dans un fichier de configuration `/etc/mosquitto/mosquitto.conf`

J’ai fait quelques modifications basiques pour:
* n’accepter que les connections du raspberry pi lui-même (`localhost`)
* ajouter un peu d’identification (mais pas de chiffrement ou d'authentification, car j’ai un gros doute sur les capacités d’un arduino dans le domaine). C'est moins résistant, mais a priori suffisant.
* faciliter la lecture des logs

Pour créer le fichier de mot de passe nécessaire à l'identification :

     sudo mosquitto_passwd -c /etc/mosquitto/passwd phytotron

puis deux fois le mot de passe. Par exemple « biotronic »

Enfin un fichier avec les contrôles d’accès : `/etc/mosquitto/mosquitto.acl`

Ici, tout le monde est en lecture seul (y compris une connexion anonyme) et seul l’utilisateur _phytotron_ a les droits de lecture et d’écriture sur tous les topics.