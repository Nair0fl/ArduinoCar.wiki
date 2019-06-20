# Mode Autonome

## Avancer

En mode de fonctionnement autonome, le véhicule se déplace sans avoir besoin de recevoir des instructions de l'utilisateur. Dès le démarrage, les deux moteurs sont activés pour le faire avancer. De plus, afin de se défendre et/ou dégager le chemin, le robot balance en permanence son couteau de gauche à droite.

## Détecter les obstacles

Le capteur ultrason, monté sur un servo-moteur, balaye l'avant du robot pour détecter d'éventuels obstacles. La distance entre un objet et le robot est déterminée en calculant le temps entre l'émission d'un signal ultrason par l'émetteur et sa réception par le récepteur.

Lorsqu'un objet se trouve trop proche, le robot se stoppe. Il va alors effectuer une rotation sur lui-même jusqu'à trouver une direction dégagée vers laquelle il pourra avancer. Lors de cette recherche, le klaxon est activé pour le plaisir de nos oreilles.

## Passer en mode manuel

En mode autonome, le robot reste toujours à l'écoute d'éventuels signaux bluetooth en provenance de la manette. Il peut ainsi être passé en mode manuel rapidement et à distance.

