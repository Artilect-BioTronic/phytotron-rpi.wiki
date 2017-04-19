# Installation
Python est déjà présent sur le système Raspbian Lite mis quelques paquets vont nous manquer:

    sudo apt-get install python3-pip python3-picamera libav-tools sense-hat

* python3-pip va nous aider à installer les paquets Python.
* python3-picamera : permet d'utiliser facilement un module Picamera en Python
* libav-tools : va fournir les outils nécessaires pour transformer les images de la PiCamera en une vidéo "time-lapse"
* sense-hat (optionnel) : il ajoute le support (Python et autre) du « Sense Hat » une carte d’extension pour Raspberry Pi bien pratique pour quelques tests (https://www.raspberrypi.org/products/sense-hat/).

On installe ensuite les paquets Python pour MQTT (qui nécessite `setuptools` qui a besoin de la dernière version à jur de pip) et pour la communication sur port série :

    sudo pip3 install --upgrade pip3
    sudo pip3 install setuptools
    sudo pip3 install paho-mqtt PySerial

Et on reboot pour la prise en charge du Sense-Hat (seulement si vous l'utiliser).

# Premier script

Le script sh2mqtt.py récolte et affiche les données environnementales (températures, humidité et pression) via le Sense Hat et les publie sur le serveur Mosquitto avec la date de la prise de la mesure. Le tout dans des topics dédiés.

La qualité de service est fixé à 2 (soit la meilleure/plus fiable : une livraison avec un handshake en 4 étapes) et la rétention activée (‘retain’=True) pour que le contenu soit gardé pour les clients se connectant après la publication de la mesure.

On peut vérifier que tout fonctionne en se connectant en SSH au raspberry pi :

    ssh pi@192.168.0.99
    cd python/sensehat2mqtt
    ./sh2mqtt.py
    mosquitto_sub -d -t sense_hat/#

On doit obtenir quelque chose comme ça :

    pi@phytotron_rpi:~/python/sensehat2mqtt $ ./sh2mqtt.py
    2017-04-01_13:46:31
    Temperature: 30.5241546631 degC
    Humidity: 34.9909210205 %rH
    Temp. from humidity: 30.5241546631 degC
    Pressure: 1006.65600586 mbar
    Temp. from pressure: 29.7374992371 degC
    pi@phytotron_rpi:~/python/sensehat2mqtt $ mosquitto_sub -d -t sense_hat/#
    Client mosqsub/1710-phytotron_ sending CONNECT
    Client mosqsub/1710-phytotron_ received CONNACK
    Client mosqsub/1710-phytotron_ sending SUBSCRIBE (Mid: 1, Topic: sense_hat/#, QoS: 0)
    Client mosqsub/1710-phytotron_ received SUBACK
    Subscribed (mid: 1): 0
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/temperature_p/date', ... (19 bytes))
    2017-04-01_13:46:31
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/temperature_p/value', ... (1 bytes))
    29.7374992371
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/pressure/date', ... (19 bytes))
    2017-04-01_13:46:31
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/pressure/value', ... (1 bytes))
    1006.65600586
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/temperature_h/date', ... (19 bytes))
    2017-04-01_13:46:31
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/temperature_h/value', ... (13 bytes))
    30.5241546631
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/humidity/date', ... (19 bytes))
    2017-04-01_13:46:31
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/humidity/value', ... (13 bytes))
    34.9909210205
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/temperature/date', ... (19 bytes))
    2017-04-01_13:46:31
    Client mosqsub/1710-phytotron_ received PUBLISH (d0, q0, r1, m0, 'sense_hat/temperature/value', ... (13 bytes))
    30.5241546631


