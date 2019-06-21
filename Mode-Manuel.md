# Le mode Manuel

## La Manette
### Hardware
![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/schemaController.001.jpeg)

Pour la création de notre manette, qui contrôle l'Arduino Car, nous avons eu besoin de deux éléments principaux. 
* Un keypad matriciel : qui permet de faire l'interfance entre l'homme et le raspberry.
* Un raspberry : qui permet de traiter les signaux envoyés par le keypad et d'envoyer un signal bluetooth à la voiture.

### Software

Pour développer la manette nous avons utilisé le langage Python version 3. Dans un premier temps nous avons implémenté la communication bluetooth grâce à la bibliothèque Bluepy. 
#### L'appareillage bluetooth
` devices = scanner.scan(0.35)`  
    `periph = None  `  
    `for ii in devices:  `  
        ` if ii.addr == '34:03:de:34:94:69':  `  
            ` periph = Peripheral(ii.addr)  `  
        ` continue  `

Grâce à ce bout de code nous scannons les appareils bluetooth disponibles. Pour l'appareil avec l'adresse mac 34:03:DE:34:94:69 nous nous connectons. 

Une fois connecté à l'appareil nous allons, le programme s’exécute jusqu'à la déconnexion. En effet si l'appareillage se termine une exception se lève et interromps le programme. 

#### L'envoie de message
Un message bluetooth est envoyé lors de la réception d'un évenement sur le keypad avec la valeur saisie. 

Le keypad fonctionne comme une matrice. A chaque ligne une pin est attribué, et pareillement pour les colonnes. Grâce à cela nous pouvons connaitre la touche appuyé en associant une ligne et une colonne a une valeur. 

Lorsqu'une valeur du keypad est saisie alors nous envoyons une commande grâce à `             peripheral.write((str(digit)).encode('ascii'))`