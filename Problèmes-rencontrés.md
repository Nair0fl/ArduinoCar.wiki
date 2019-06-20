# La manette initiale
Nous avons voulu développer une manette en connexion Bluetooth pour diriger la voiture en mode manuel. Nous avions à disposition un seul module Bluetooth pour l’arduino. C’était donc la première contrainte de la manette. Le Raspberry a un module bluetooth intégré, nous avons donc pensé à faire la manette sur le Raspberry et à la connecter en bluetooth à l’arduino qui se situe sur la voiture. Le premier point à aborder était donc la connexion du raspberry à l'arduino afin de lui transmettre les données d'un joystick branché sur le raspberry. 

# La réalisation 
Une fois la connexion établie, nous avons voulu branché le joystick sur le Raspberry mais nous avons rencontré un point de blocage. En effet, le Raspberry ne possède pas d'entrées analogiques nécessaires au fonctionnement du joystick. Nous devions donc utiliser un convertisseur analogique digital nommé MPC3008 mais il ne fait pas parti des composants disponible pour la réalisation de notre projet. Nous avons cherché d'autre solution pour brancher le joystick mais nous manquions de pièces pour chaque solutions, le problème étant toujours le manque d'entrée analogique. Après de longues recherches, nous avons fini par abandonner et décider d'utiliser un Numpad en guise de manette, celui-ci ne nécessitant pas d'entrée analogique nous offrait une solution de recours réalisable.

# Solution principale envisagée
La première solution que nous avons envisagé était celle du site https://www.raspberrypi-spy.co.uk/2014/04/using-a-joystick-on-the-raspberry-pi-using-an-mcp3008/.
Contrairement à l'arduino, l'absence d'entrée analogique sur le raspberry complexifie la connexion du joystick.
En effet, les branchements nécessaires étaient beaucoup plus compliqués que pour l'arduino. 

Voici le schéma du branchement tiré du site cité ci-dessus :
![Schéma Joystick pour Raspberry](https://www.raspberrypi-spy.co.uk/wp-content/uploads/2014/04/MCP3008_joystick-1024x931.png)

Le convertisseur analogique que l'on peut apercevoir sur le schéma est le convertisseur MPC3008.
Le conversion se fait donc de l'analogique vers le numérique. C'est un module spécifique à Raspberry qui peut être très utile pour la manipulation de module destinés à l'arduino comme le joystick que nous voulions utiliser.
Voici le schéma des entrées et sorties du MPC3008 :
![MPC3008](https://www.raspberrypi-spy.co.uk/wp-content/uploads/2013/10/mcp3008-e1397762478714.png)

Sans ce module, la réalisation de notre manette à l'aide de joystick est donc tombée à l'eau. Nous avons ensuite hésité à développer une application avec Ionic pour faire une manette virtuelle afin de pouvoir diriger la voiture à l'aide d'un smartphone. Cette solution aurait été simple et efficace mais rendait le Raspberry inutile dans notre projet ce qui nous a paru dommage par rapport au travail effectué pour établir la connexion bluetooth entre le Raspberry et l'Arduino. C'est à ce moment là que nous avons décidé de continuer avec le Raspberry en remplaçant notre idée de joystick par un numpad étant donné que ce module nous offrait plus de possibilités d'interaction avec la voiture en intégrant la direction de la voiture, l'activation du klaxon ainsi que l'action du couteau en plastique fixé sous la voiture.