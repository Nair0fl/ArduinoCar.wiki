# Cadre du projet

Dans le cadre du cursus du Master, nous avons choisi la majeur Internet Of Things. Nous avons pu apprendre comment fonctionnait les cartes Arduino / Raspberry qui sont la base de l'IOT. Afin d'appliquer les connaissances nouvellement acquises nous avions à mettre en oeuvre un projet. Pour ce projet nous avons choisis de créer une voiture autonome et qui peut passer en mode manuel. 
 
# Présentation du projet

## Fonctionnalités

Le véhicule que nous avons réalisé est contrôlé par une carte Arduino, alimenté par des piles, et peut fonctionner en mode manuel, contrôlé par l'utilisateur, ou en mode autonome grâce aux capteurs qui le composent.

Les deux moteurs qui le propulsent sont contrôlables individuellement, ce qui permet de le diriger facilement.

Grâce à son émetteur et son récepteur ultrason, il est capable de détecter les obstacles se situant devant lui, et ainsi réagir à son environnement. Cela s'avère particulièrement utile lorsque le véhicule fonctionne en mode autonome afin d'éviter les obstacles. Ce capteur est monté sur un servo-moteur qui va fonctionner en permanence et ainsi permettre de disposer d'un champ de vision plus important.

Afin de se défendre face à une éventuelle rencontre hostile, un second servo-moteur est utilisé pour manipuler un couteau à l'avant du véhicule.

En mode manuel, notre véhicule est équipé d'un récepteur bluetooth recevant les instructions en provenance d'une télécommande, et les transmettant à la carte Arduino qui pourra alors commander les moteurs en conséquence.

## Composants

Pour créer notre véhicule nous avons besoin de :
* Un kit de voiture Arduino (ex : [celui-ci](https://www.amazon.fr/Ils-Ultrasonic-Tracking-Moteur-Arduino/dp/B0769H4FP9/ref=sr_1_14?keywords=Arduino+Car&qid=1561018404&s=gateway&sr=8-14))
* Un module Bluetooth HM-10 pour Arduino
* Un servo-moteur
* Un couteau de la salade Mix ![](https://www.mix-snacking.com/wp-content/uploads/2018/05/coffretspeck2.png)
* Un Rasberry Pi A+ 2018
* Un keypad 4 matrice
* Un passif buzzer
