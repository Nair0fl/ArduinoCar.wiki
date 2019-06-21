# Le mode Manuel

## La Manette
### Hardware
![](https://github.com/Nair0fl/ArduinoCar/blob/master/img/schemaController.001.jpeg)

Pour la création de notre manette, qui contrôle l'Arduino Car, nous avons eu besoin de deux éléments principaux. 
* Un keypad matriciel : qui permet de faire l'interfance entre l'homme et le raspberry.
* Un raspberry : qui permet de traiter les signaux envoyés par le keypad et d'envoyer un signal bluetooth à la voiture.

### Software

Pour développer la manette nous avons utilisé le langage Python. Dans un premier temps nous avons implémenté la communication bluetooth grâce à la bibliothèque Bluepy. 

` devices = scanner.scan(0.35)  
  periph = None  
    for ii in devices:  
      if ii.addr == '34:03:de:34:94:69':  
        periph = Peripheral(ii.addr)  
        continue  `

Grâce à ce bout de code nous scannons les appareils bluetooth disponibles. Pour l'appareil avec l'adresse mac 34:03:DE:34:94:69 nous nous connectons. 