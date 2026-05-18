# ROS2
Suivre les instructions du [readme](https://github.com/VictorDubois/krabi/blob/main/README.md), et de [la simulation, qui explique aussi comment installer ROS](https://github.com/VictorDubois/krabby_description)

sudo apt install ros-humble-gazebo-ros-pkgs


<details>
<summary>ROS1 (obsolete)</summary>

# ROS1 (obsolete)

Récupérer la VM: (me contacter). Tout y est déjà configuré !

![image](https://user-images.githubusercontent.com/17141830/196029116-e638dd5f-98b4-4506-9f47-9417c2dbc232.png)


Une fois la VM installée, ajouter votre clé publique comme décrit [ici](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh)

Mettre les repos à jour: 
```console
cd ~/Documents/Code/catkin_ws/src/krabi
git fetch
git checkout 'la branche_de_votre_choix'
git submodule update
```

Si vous voulez faire de la simu en plus, se mettre à jour sur le repo de simu:
```console
cd ~/Documents/Code/catkin_ws/src/eurobot2020_gazebo/
git fetch
git checkout 'la branche_de_votre_choix'
```

Pour accéder au robot, il faut :
- modifier le .bashrc pour indiquer l'IP du PC
- ajouter le hostname du PC, dans le /etc/hosts du robot
- rebooter le robot (?)
</details>