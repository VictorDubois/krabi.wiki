# ROS ?
[Robot Operating System](https://www.ros.org/). À la base c'est un mécanisme de communication inter-process (IPC), dédié à la robotique, et collaboratif (on peut récupérer plein de modules open source). C'est le middleware qui tourne sur la raspberry-pi, et qui gère toute l'intelligence du robot. 

# Les modules principaux
Ce sont les noeuds C++ fait maison, qui tournent sur la Raspberry Pi.

## [main-strategy](https://github.com/VictorDubois/main-strategy)
C'est le maître du déplacement : il récupère toutes les informations haut niveau (où est le robot, où il faut aller, quel obstacle il faut éviter, dans quel mode de pilotage on doit être), et sort une commande de vitesse pour la carte moteur.
![image](https://user-images.githubusercontent.com/17141830/200116499-d50a322b-318d-457e-b238-26a08dddc8d2.png)

## [goal-strategy](https://github.com/VictorDubois/goal_strategy)
C'est la stratégie haut niveau. Elle choisi quelle action réaliser, et indique à la main-strategie par quel point d'étape intermédiaire passer pour y arriver. Pour cela, elle utilise un graphe fait à la main, dont chacun des noeuds est une action à réaliser (ou un point d'étape intermédiaire).

Une fois arrivé sur un point objectif, elle va si besoin piloter le robot dans des modes spécifiques (ex : recalage bordure), et piloter les actionneurs (bras, pompe à vide, etc). Elle gère également le score.

Note : c'est la principale partie à changer d'une année à l'autre !

![image](https://user-images.githubusercontent.com/17141830/200116742-481abffd-f125-44db-bf22-8be7153d6c7d.png)

## [lidar-strat](https://github.com/VictorDubois/lidar_strategy)
Se charge d'analyser/pré-traîter les obstacles (lidar, aruco envoyés par le mat central, et obstacles statiques connus dans la carte). Elle envoi alors à la main-strategy l'obstacle le plus dangereux à prendre en compte, en fonction de la distance, de l'orientation (en face c'est plus dangereux que sur le côté, et du type (il faut prendre plus de marge avec un robot qu'avec une bordure du terrain).
Et ce, vers l'avant et vers l'arrière (donc 2 obstacles envoyés)

![image](https://user-images.githubusercontent.com/17141830/200116781-629480ce-40a3-4b81-bcfa-c74253170457.png)

## Les microcontrôleurs
Un pour l'Arduino des actionneurs, et un pour le STM32

### Krabi V2
La raspberry communique en CAN avec les microcontrôleurs.

Chaque module qui communique sur le CAN ([krabi-can-broker](https://github.com/VictorDubois/krabi-can-broker) côté Raspi, mais aussi [la carte moteur](https://github.com/VictorDubois/Motor-board-STM32-CAN) et [la carte actionneurs](https://github.com/VictorDubois/ActuatorBoardCode)) inclus [la définition des messages](https://github.com/VictorDubois/CanStruct) en tant que submodule.

### Krabi V1
La raspberry communique en Uart over USB avec les microcontrôleurs. Côté Raspi, c'est géré par :
- ROS1: [rosserial](https://wiki.ros.org/rosserial) (protocol générique)
- ROS2: protocol custom : [krabi_fast_serial_broker](https://github.com/VictorDubois/krabi_fast_serial_broker) (et anciennement [krabi_python_serial_broker](https://github.com/VictorDubois/krabi_python_serial_broker))

## Le SLAM (localisation lidar)
### ROS 2
On a commencé les travaux avec [AMCL de NAV2](https://docs.nav2.org/configuration/packages/configuring-amcl.html)

### ROS 1
On a fait des expérimentations avec un ICP venant de [IRIS_LAMA](https://github.com/iris-ua/iris_lama), et un filtre de Kalman venant de [Robot Localization](https://docs.ros.org/en/noetic/api/robot_localization/html/index.html)

## Le detecteur Aruco (camera)




# Trucs et Astuces

## Panic !

Alerte, j'ai une erreur ultra cheloux, Google ne donne rien, alors que j'étais juste en train de rebuild (par exemple après une mise à jour)

Genre :

<img width="1866" height="355" alt="image" src="https://github.com/user-attachments/assets/8312579e-5ccf-4c48-9f2e-9e4922d45e2d" />

ou 

<img width="1866" height="355" alt="image" src="https://github.com/user-attachments/assets/ba31c9f8-ff39-4147-a6a4-ad29738be651" />

Pas de panique, en général, il suffit de supprimer ~/krabi_ws/build et ~/krabi_ws/install (faire un back-up quand même, au cas où !), et de rebuilder.

Attention : krabuild va chercher ~/krabi_ws/install/setup.sh => ce n'est pas nécessaire quand on a tout supprimé, vu qu'il n'y a rien à charger ici de toute manière. Deux possibilités : faire le reste de krabuild à la main, on réutiliser le install/setup.sh du backup

## Debug

En cas de segfault, le plus simple est de lancer le node qui crash avec gdb. Et les executables des nodes, dans ROS, sont placés dans install/nom_du_node/lib/nom_du_node. Et le dossier install est voisin du dossier src, à la racine du workspace

Exemple, pour goal_strategy:
`gdb krabi_ws/install/goal_strategy/lib/goal_strategy/goal_strategy_node`

Ensuite, pour lancer : `run`
Et si ça crash, pour afficher la call stack : `bt` (= backtrace)

Pour attacher un debugger, c'est un peu plus compliqué (procédure à compléter, la prochaine fois que ça arrive)

## Tests

Pour lancer l'ensemble des tests : `krabuild && colcon test` (il faut être dans le dossier racine)
Ou mieux : `krabiTest` (qui build, et skip certains packages externes dont les tests ne passent pas)

Pour avoir plus de détails sur un test qui rate (ici main_strategy) : `krabuild && ctest --test-dir build/main_strategy --output-on-failure`