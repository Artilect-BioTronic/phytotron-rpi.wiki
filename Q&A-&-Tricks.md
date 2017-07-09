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

Je peux nettoyer tous les topics de _topic2clean_ en utilisant la boucle:

    while read -r line
    do
       mosquitto_pub -r -m "" -t ${line%% *}
    done < topic2clean

De manière plus claire, j'ai écrit le script:

    #!/bin/bash
    
    # use to clean old unused topics
    # if needed you will add option to mosquitto_pub : -u user -P passwd
    
    USAGE="usage: mosquitto_clean.bash <file>
    it will clean old unused topics
    <file>  lists topics to clean, one on each line"
    
    if [ $# -lt 1 ]; then
       echo "$USAGE"; exit
    fi
    
    while read -r line
    do
       mosquitto_pub -r -m "" -t ${line%% *}
    done < $1

Je le lance par la commande:

    mosquitto_clean.bash topic2clean