# Architecture

![schema_robot drawio](https://user-images.githubusercontent.com/17141830/198833736-3d40951a-4bb4-438b-9a2d-9a6d8c23c8a2.svg)
Le .svg est téléchargeable est modifiable en tant de schéma sur https://app.diagrams.net

# PCBs maison

Le robot comporte deux carte elec maison.

## [Carte de contrôle moteur](https://github.com/VictorDubois/MotorBoard)
Contrôle deux moteurs DC, avec lecture du courant, et opto-isolation. Compatible Arduino Leonardo, Arduino Mega, et STM32F303RE

Réalisée sur Eagle PCB.

Pilotée par un [STM32F303RE (firmware ici)](https://github.com/VictorDubois/Motor-board-STM32-rosserial)
Communication : grâce à [rosserial STM32](https://github.com/yoneken/rosserial_stm32), la carte est vue comme un node ROS. Cf [generate_stm32](https://github.com/VictorDubois/krabi/wiki/Commandes-utiles)

État : V2, fiable, une seule reprise : une pull (down?) sur "brake", pour éviter que le robot ne se déplace si le microcontrôleur n'est pas bien initialisé/alimenté.

## [Carte actionneurs/divers](https://github.com/VictorDubois/Actuators-board)
Contrôle:
- des servomoteurs (avec DC/DC)
- 4 transistors de puissance (pour l'instant utilisés pour des pompes à vide/électrovannes)
- deux capteurs de pression différentiels
- un LCD via I2C

Réalisée avec KiCad 6

Pilotée par un [arduino Mega (firmware ici)](https://code.electrolab.fr/Victor/rosserial-varspeedservos)
Communication : grâce à [rosserial](http://wiki.ros.org/rosserial), la carte est vue comme un node ROS. Cf [generate_arduino](https://github.com/VictorDubois/krabi/wiki/Commandes-utiles)

État : V1, pas mal bidouillée/retouchée pour la rendre fonctionnelle. V2 souhaitée.
- Le contrôle des DC/DC via PMOS ne marche pas (ils sont toujours alimentés). 
- L'I2C n'est pas très fiable : il arrive que l'écran glitch. Potentiellement dû à la piste 5V trop étroite et sans condensateur ?
- Besoin d'ajouter des condensateurs sur les alim de servo
- Ajouter des voies de servomoteurs (certaines ont été mobilisées comme emplacement de condensateur)