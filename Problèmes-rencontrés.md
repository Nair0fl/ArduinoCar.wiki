# La manette initiale
Nous avons voulu développer une manette en connexion Bluetooth pour diriger la voiture en mode manuel. Nous avions à disposition un seul module Bluetooth pour l’arduino. C’était donc la première contrainte de la manette. Le Raspberry a un module bluetooth intégré, nous avons donc pensé à faire la manette sur le Raspberry et à la connecter en bluetooth à l’arduino qui se situe sur la voiture. Le premier point à aborder était donc la connexion du raspberry à l'arduino afin de lui transmettre les données d'un joystick branché sur le raspberry. 

# La réalisation 
Une fois la connexion établie, nous avons voulu branché le joystick sur le Raspberry mais nous avons rencontré un point de blocage. En effet, le Raspberry ne possède pas d'entrées analogiques nécessaires au fonctionnement du joystick. Nous devions donc utiliser un convertisseur analogique digital nommé KY-053 mais nous n'en avions pas sous la main. Nous avons cherché d'autre solution pour brancher le joystick mais nous manquions de pièces pour chaque solutions, le problème étant toujours le manque d'entrée analogique. Après de longues recherches, nous avons fini par abandonner et décider d'utiliser un Numpad en guise de manette, celui-ci ne nécessitant pas d'entrée analogique nous offrait une solution de recours réalisable.

# Solution principale envisagée
La première solution que nous avons envisagé était celle du site https://www.raspberrypi-spy.co.uk/2014/04/using-a-joystick-on-the-raspberry-pi-using-an-mcp3008/.
Contrairement à l'arduino, l'absence d'entrée analogique sur le raspberry complexifie la connexion du joystick.
En effet, les branchements nécessaires étaient beaucoup plus compliqués que pour l'arduino. 

Voici le schéma du branchement tiré du site cité ci-dessus :
![Schéma Joystick pour Raspberry](https://www.raspberrypi-spy.co.uk/wp-content/uploads/2014/04/MCP3008_joystick-1024x931.png)