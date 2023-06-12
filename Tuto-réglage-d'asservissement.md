# **Work in progress**
Todo : ajouter des vidéos

## Intro
Régler un asservissement PID, c'est pas toujours évident la première fois. Il existe une technique assez simple pour arriver rapidement à un pré-réglage : Ziegler Nichols. Idéalement, il faut fine-tuner après, mais c'est déjà pas mal. La [page wikipedia](https://fr.wikipedia.org/wiki/M%C3%A9thode_de_Ziegler-Nichols) est très bien, mais pas forcément très explicite, donc voici un tuto pas à pas.

## Pré-requis
- Savoir ce qu'est un PID
- Avoir un code PID fonctionnel, sur lequel on peut régler les coefficient proportionnel (Kp), intégral (Ki) et dérivé (Kd)
- Avoir un moyen de récupérer un graph de la donnée à asservir en fonction du temps (avec des unités !)
- Avoir un truc à asservir. Pour moi c'est mon robot, dont je dois asservir la vitesse angulaire

## Trouver le gain critique (Ku)
- Mettre Ki et Kd à 0
- Tester une valeur de Kp
- Lancer le système, par exemple avec une consigne nulle ou un échelon
- Si le système n'oscille pas, il faut augmenter Kp. S'il oscille, il faut baisser Kp. Idéalement, il faut regarder le graph, pour être sûr de si ça oscille ou pas, c'est pas forcément évident
- Recommencer jusqu'à trouver la valeur limite de Kp, qu'on appellera Ku

Dans mon cas, je trouve Ku = 0.18 (unité arbitraire)

## Trouver la période d'oscillation (Tu)
Il suffit de le lire sur le graph. Ne pas hésiter à laisser le système osciller pas mal de fois (>10 si possible), pour avoir une valeur moyenne.
![Screenshot from 2022-11-20 22-13-52_angular_0 075](https://github.com/VictorDubois/krabi/assets/17141830/e016bc00-7d3a-4c0e-ac62-81b4b3bdd18e)

Ici, ça donne 49 oscillations en 6 secondes (6388 - 6382) => 8.16Hz
Tu = 0.122s

## Calculer les coefficients
Il suffit de retourner au tableau de la [page wikipedia](https://fr.wikipedia.org/wiki/M%C3%A9thode_de_Ziegler-Nichols). On peut choisir une des lignes, selon le comportement voulu. Je prends la ligne "PID", car j'ai les 3 coefficients de disponibles, et ce n'est pas très grave s'il y a des dépassements pour mon application. On peut ignorer Ti et Td.

Ça donne donc :
- Kp = 0.6 * Ku = 0.6 * 0.18 = 0.108
- Ki = 1.2 * Ku / Tu = 1.2 * 0.18 / 0.122 = 1.77
- Kd = 3 * Ku * Tu / 40 = 3 * 0.18 * 0.122 / 40 = 0.00162

Je rentre ces coefficients, et le robot commence à bien mieux suivre les consignes !

![Screenshot from 2022-11-20 23-28-19](https://github.com/VictorDubois/krabi/assets/17141830/158a547c-1aad-4f46-a9a5-8086097b9f26)

C'est pas encore parfait, ça oscille un peu trop. Mais il m'a suffit de peaufiner le Ki, et je suis rapidement arrivé à ce réglage, qui m'a convenu :)

![Screenshot from 2022-11-20 23-28-48](https://github.com/VictorDubois/krabi/assets/17141830/6d23431e-cbb8-4095-ac18-bd0f33aacb07)

(note : le décalage entre les deux courbes est notamment dû à la latence de comm' entre ma raspi et mon STM32 : cmd_vel est pré communication, et l'odom est après un cycle complet)

