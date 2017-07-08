J'ai retenu 3 systèmes pour faire une interface graphique Web plus pertinente qu'OpenHab (qui est prévu pour de la domotique):
  * ElasticSuite : Elastic Search + Kibana
  * GNU R + Shiny + une BdD
  * Python + Flask-Bootstrap + D3.js + une BdD

## ElasticSuite

Licence Apache 2.0

Avantage:
  * moderne avec une belle esthétique
  * possibilité de faire considérablement grossir le projet
  * embarque la base de données sous forme de moteur de recherche
  * Kibana pour le tableau de bord

Inconvénient:
  * grosse artilerie, probablement surdimensionné pour le Phytotron
  * risque de devenir une usine à gaz
  * doute sur le tableau de bord : possible de l'utiliser pour paramétrer ou seulement de la lecture d'info ?

=> probablement plus pertinent pour le projet voisin de ferme aquaponique.

## GNU R + Shiny

GPL et AGPLv3

Avantage :
  * embarque tout sauf la base de données : graphe, saisie de paramètre (meme complexe)
  * orientation statistique et calcul scientifique

Inconvénient :
  * très peu voire pas d'utilisateur au Fablab, encore moins de développeur et eu d'autre utilisation a priori => risque sur la maintenabilité à terme
  * version OpenSource limitée (option de sécurité limité à la version Pro)

## Python + Flask-Bootstrap + D3.Js

Licences : PSFL, MIT et BSD (toutes OpenSource et libres)

Python pour le code, 
Flask-Bootstrap (module Python) pour générer le site multiplateforme, 
D3.js pour les graphes dynamiques

Avantage :
  * technologies éprouvées et utilisées aux Fablab
  * Python déjà utilisé pour le projet
  * léger et rapide adapté a Raspberry Pi

Inconvénient :
  * plus de code à produire


Préférence personnelle (arofarn) pour la 3e solution.