####  Q: Comment effacer des anciens messages dans MQTT ?
Si je publie un message de test avec l'option retain, je vais le voir réapparaitre à chaque fois que je me reconnecte au broker MQTT; cela encombre l'écran.

    PS1$ mosquitto_sub -v -t "phytotron/test/#"
    phytotron/test/mesure/tempOut 14.7
    phytotron/test/mesure/tempIn 25.8

Pour effacer un ancien message il faut en publier un nouveau avec l'option retain sur le meme topic et avec un contenu vide (precisez eventuellement le mot de passe):

    PS1$ mosquitto_pub -r -t phytotron/test/mesure/tempOut -m ""


Comme il peut y avoir beaucoup de cadavres, voilà comment nettoyer de nombreux messages en même temps. 

Je fais une liste des topics qui contiennent des messages à nettoyer, je les redirige dans un fichier:

    mosquitto_sub -v -t "phytotron/test/#" > topic2check

On arrête la commande par ctrl-C.

Le fichier contient des messages valides et des vieux messages à effacer. J'édite le fichier pour sélectionner à la main, ou je le fais avec un grep. Par exemple:

    grep -e phytotron/test -e oldtopic/inutile topic2check  >  topic2clean


