Welcome to the Krabi wiki!



<details>
<summary>Ancienne todo-list (obsolete)</summary>

# Todo list

## Long terme
- [x] Passer à ROS2
- [x] Capteur de vide 
- [x] Orientation plus punchy 
- [X] Augmenter la vitesse 
- [ ] Modélisation du bras 
- [x] Loc lidar 
  - [x] Résoudre le bug de symétrie centrale
- [x] [EKF for localisation](http://docs.ros.org/en/noetic/api/robot_localization/html/index.html)
- [ ] IMU ?
- [x] Refaire PCB servo
- [x] 3D du robot 
- [ ] Image jetson https://github.com/jetsonhacks/installROS 
- [ ] Détection d'Aruco par le robot 
- [ ] Prise en compte des autres robots dans la strat dijkstra
- [ ] Réactiver le contournement d'adversaire


## Court terme

### Asserv 
- [x] Zygler-Nichols en lin/rot 
  - [x] Vérifier stabilité 
  - [x] Checker la réponse à des ordres de main_strat 
- [X] Fiabiliser déplacement 
- [x] Odom_lighter 
   - X, Y, Rz, Vx, Wz, header 
   - current_left, current_right => à part ? 
- [x] Debug encoder read 
- [x] Really debug encoder read 
- [ ] Augmenter la vitesse linéaire

### Code 
- [x] Debug simulation (gazebo sends odom instead of krabby/odom) 
- [x] Rotation 90° terrain 
- [x] position de départ unifié (un seul fichier de conf)
- [X] Vrai distances pour les obstacles fixes, rapprocher les obstacles dynamiques (dev, offsets à tester)
- [X] Limiter la vitesse linéaire avant la vitesse angulaire
- [X] Limiter l'accélération linéaire avant l'accélération angulaire

- [ ] Check la loc à vitesse angulaire plus faible, pour voir si on arrête d'overshoot
- [ ] Faire un log aux points cardinaux (0, 90°, 180°, etc)
#### Arrêter de se cogner
- [X] Refaire le graph
- [ ] Implémenter un pansement
- [ ] Réactiver la prise en compte neuronale des obstacles
- [ ] Implémenter une méthode des potentiels (ou autre planif de trajectoire)

### Méca 
- [X] Actionneur basique (déplacer un gateau)
- [x] Deuxième base roulante (WiP @pixi)
  - [x] Support de codeurs
  - [x] Bloc moteur
  - [x] Plaque modulaire ?

### Elec 
- [x] [Refaire la carte servo/actionneurs/écran](https://github.com/VictorDubois/krabi/wiki/Elec#v2)

</details>