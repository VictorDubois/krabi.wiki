Le robot comporte deux carte elec maison.

# [Carte de contrôle moteur](https://github.com/VictorDubois/MotorBoard)
Contrôle deux moteurs DC, avec lecture du courant, et opto-isolation. Compatible Arduino Leonardo, Arduino Mega, et STM32F303RE

Réalisée sur Eagle PCB.

État : V2, fiable, une seule reprise : une pull (down?) sur "brake", pour éviter que le robot ne se déplace si le microcontrôleur n'est pas bien initialisé/alimenté.

# [Carte actionneurs/divers](https://github.com/VictorDubois/Actuators-board)
Contrôle:
- des servomoteurs (avec DC/DC)
- 4 transistors de puissance (pour l'instant utilisés pour des pompes à vide/électrovannes)
- deux capteurs de pression différentiels
- un LCD via I2C

Réalisée avec KiCad 6

État : V1, pas mal bidouillée/retouchée pour la rendre fonctionnelle. Le contrôle des DC/DC via PMOS ne marche pas (ils sont toujours alimentés). L'I2C n'est pas très fiable : il arrive que l'écran glitch. V2 souhaitée.