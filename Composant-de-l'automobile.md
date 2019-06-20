# Composant de l'automobile
Pour monter l'Arduino Car, nous nous sommes basés sur la documentation officielle en anglais fournis avec le kit.
Vous retrouverez la version traduite en français par nos soins ci-dessous.

## Ensemble des pièces fournis au sein du kit.
![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2011.39.42.png)

## Monter la roue arrière

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d’écran%202019-06-20%20à%2011.38.50.png)

Dans un premier temps, il est nécessaire de déterminer quel est le haut du support du véhicule. Vous pouvez utiliser l'Arduino pour vous guider.
Ensuite fixer la roue arrière avec des vis M3 5mm et les boulons correspondant.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2011.38.56.png)

## Monter le arduino et le sensor shield
![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2011.58.42.png)
- Viser les deux 'spacer' sur le haut 2 vis M3 5mm
![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2011.58.49.png)
- Placer le arduino sur les deux spacer et visser avec les même vis
- Monter le Arduino Sensor Shield sur le Arduino en vous assurant que chaque pin soit connecté. 

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2011.59.08.png)

## Monter les moteurs
Pour les deux moteurs, il est nécessaire de réaliser la procédure suivante : 
- Sélectionner un câble rouge et un câble noir pour chaque moteur. Fixer le sur le moteur (via soudure ou autres procédés de fixation).
- Placez le support en plastique depuis le haut du support. Alignez le motor , et insérez deux vis M3.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2013.37.55.png)

## Monter le Switch, la Batterie, et le L298N

- Inserer le switch sur le haut du support entre les deux moteurs
- Localiser le support de la batterie au travers du support et insérer deux vis avec des boulons

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2015.30.14.png)

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2015.34.24.png)
- Supprimer les 3 caches sur le L298N board en tirant dessus.
- Monter le L298N board sur les deux 'spacers' avec 2 autres vis 5mm

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2015.34.33.png)

## Assembler le capteur à ultra-son
- Limer les deux hélices afin qu'il y ait seulement 3 trous et que la fin soit assez fin pour passé dans le support
- Mettre les hélices dans le support et visser.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2016.00.42.png)

-Utiliser la plus grosse vie pour attacher le servo moteur à la base

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2016.00.49.png)

- Utiliser 2 vis 7mm pour lier les deux parties du stockeur afin de caler le moteur.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2016.00.56.png)

Strap the ultrasonic sensor, pins up, to the mount with two twist ties looped around the two transducers

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2016.01.02.png)

- Viser le support sur la base.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2016.15.48.png) 

## Ajouter un second servo moteur

Dans l'espace rectangulaire à l'avant, vous pouvez ajouter une second servo moteur à l'aide de deux petites visses.
L'hélice doit se trouver dans la partie inférieur.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/servo_2.png)

Il peut être nécessaire de retirer les deux petites visses dans le servo moteur afin de faire passer les câbles.

A l'aide d'une visse fixer le couteau à l'hélice.

## Connecter l'alimentation et les moteurs.

- Connecter le cable rouge de la batterie vers un des blocs du boutton
- Connecter l'autre câble sur l'autres bornes du bouton
- Connecter les cables du moteurs sur le L298N.(Inverser sur le robot avance à l'envers).
- Connecter deux longs câbles du cables noir de la terre vers la batterie et le cable rouge vers l'alimentation
- Connecter deux cables GND vers le sensor shield the doubled black (ground) wire to the “GND” terminal on the shield.
- Connecter deux cables d'alimentation vers le VCC terminal sur le sensor shield. 
- Connecter deux cable du sensor shiel vers le L298N.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/Capture%20d%E2%80%99e%CC%81cran%202019-06-20%20a%CC%80%2016.34.25.png)

- Connecter les autres modules.

![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/schemavoiture.001.jpeg)

## Le module bluetooth HM-10

Pour pouvoir établir une connexion bluetooth sur l'arduino, un module est nécessaire. Un camarade de la classe nous a gentillement prêté son module HM-10 personnel afin que nous puissions réaliser notre partie de commande manuelle de la voiture. 
Voici le module en question :
![HM-10](https://images-na.ssl-images-amazon.com/images/I/711sIXJXkCL._SX355_.jpg)

Source : https://www.programmez.com/magazine/article/module-hm-10-du-bluetooth-le-pour-votre-arduino-partie-1

