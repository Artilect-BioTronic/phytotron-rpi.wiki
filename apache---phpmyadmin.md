Il est pratique d'avoir un serveur web. J'ai installé apache; il y a plus léger, mais c'est du connu.

Le serveur web peut construire des pages web, auxquelles OpenHAB peut accéder.

J'utilise ce serveur pour exécuter phpmyadmin, cela permet de naviguer / éditer facilement la base mysql.

Note à l'installation: sur la raspberry, juste après l'installation, la page localhost/phpmyadmin n'était pas trouvée (d'ailleurs le répertoire /var/www/html/phpmyadmin était absent). Le problème a été résolu en éditant le fichier de config d'apache `/etc/apache2/apache2.conf` et en ajoutant cette ligne à la fin:

    Include /etc/phpmyadmin/apache.conf

