# Matériel

L'idée est de connecter les cartes Raspberry Pi et Arduino MEGA par port série direct (pas USB). Il y a donc au moins 3 connexions à faire : les deux signaux TX et RX et la masse à mettre en commun pour que tout fonctionne correctement.

Premier écueil : les tensions utilisées pour communiquer. 5V pour l'Arduino (en l'occurence, un arduino Mega) et 3.3V pour la Raspberry. Pour rendre les deux systèmes compatible, on utilise un "level shifter". En l'occurence, j'avais un petit breakout basé sur des BSS138 de chez adafruit ( https://www.adafruit.com/product/757 ). Cela ajoute deux connexion supplémentaire avec les 5V (côté arduino) et 3.3V (côté Raspberry) qui servent de références pour la conversion de niveau.

Voilà comment ça se connecte:
  - GPIO du Raspberry:
   - pin 8 (TX) -> pin A2 du level shifter
   - pin 10 (RX) -> pin A1 du level shifter
   - pin 14 (masse) -> pin GND du level shifter (côté A)
   - pin 17 (3.3V) -> pin LV du level shifter
  - arduino MEGA:
   - pin 18 (TX) -> pin B1 du level shifter
   - pin 19 (RX) -> pin B2 du level shifter
   - pin GND (masse) -> pin GND du level shifter (côté B)
   - pin 5V -> pin HL du level shifter

# Logiciel