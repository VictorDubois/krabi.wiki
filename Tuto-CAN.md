Débugging du can

Les messages envoyés entre la raspi, l'ESP32 (carte actionneur), le STM32 (carte moteur) et les moteurs C610 passent par un réseau CAN.

Affichage de messages CAN, via la raspi :
`candump can0`

```
  can0  200   [8]  00 00 00 00 00 00 00 00
  can0  202   [8]  12 32 00 00 00 32 00 00
  can0  202   [8]  12 32 00 00 00 32 00 00
  can0  201   [8]  11 DE 00 00 FF E7 00 00
  can0  202   [8]  12 32 00 00 00 05 00 00
  can0  202   [8]  12 32 00 00 00 05 00 00
  can0  202   [8]  12 32 00 00 00 05 00 00
  can0  200   [8]  00 00 00 00 00 00 00 00
  can0  02A   [8]  00 00 00 03 00 00 00 00
  can0  02C   [8]  00 00 00 00 FF 9C 01 9F
  can0  030   [8]  FF C6 00 F4 00 00 00 00
  can0  02E   [8]  00 00 00 00 00 00 00 00
  can0  202   [8]  12 32 00 00 FF BC 00 00
  can0  202   [8]  12 32 00 00 00 4F 00 00
  can0  202   [8]  12 32 00 00 FF BC 00 00
  can0  202   [8]  12 32 00 00 00 32 00 00
  can0  202   [8]  12 32 00 00 FF 05 00 00
  can0  201   [8]  11 DE 00 00 FF E7 00 00
  can0  200   [8]  00 00 00 00 00 00 00 00
  can0  02A   [8]  00 00 00 03 00 00 00 00
  can0  02C   [8]  00 00 00 00 FF F0 01 71
  can0  030   [8]  FF F7 00 D9 00 00 00 00
  can0  02E   [8]  00 00 00 00 00 00 00 00
  can0  200   [8]  00 00 00 00 00 00 00 00
  can0  202   [8]  12 32 00 00 FF E9 00 00
  can0  202   [8]  12 32 00 00 00 05 00 00
  can0  202   [8]  12 32 00 00 00 05 00 00
  can0  202   [8]  12 32 00 00 00 32 00 00
  can0  202   [8]  12 32 00 00 00 05 00 00
  can0  200   [8]  00 00 00 00 00 00 00 00
  can0  02A   [8]  00 00 00 03 00 00 00 00
  can0  02C   [8]  00 00 00 00 FF 36 01 1B
  can0  030   [8]  FF 8A 00 A6 00 00 00 00
  can0  02E   [8]  00 00 00 00 00 00 00 00
  can0  202   [8]  12 32 00 00 00 05 00 00
```
La deuxième colonne, c'est l'identifiant CAN (en hexa !). On peut retrouver les identifiants utilisés ici : 
https://github.com/VictorDubois/CanStruct/blob/main/can_structs.h



# Debugger "AX12 error" 

Exemple : là j'ai le message de diagnostique actuators_broker: AX12 errors qui s'affiche.
Il se déclenche quand ax12_read.hardwareErrorStatus != 0

ax12_read est de type [CAN::AX12Read](https://github.com/VictorDubois/CanStruct/blob/main/can_structs.h#L122)
Il faut checker le premier octet.

ax12_read correspond aux IDs entre [AX12_R1 et AX12_R6](https://github.com/VictorDubois/CanStruct/blob/main/can_structs.h#L27)
30 à 35 => 01E à 23

```
candump can0 | grep "can0  01E" (pour AX12_R1)
candump can0 | grep "can0  01F" (pour AX12_R2)
candump can0 | grep "can0  02" (pour 020 à 023)
```

=> aucun message !

Donc en fait, le message n'est jamais envoyé ?
Effectivement, /krabi_ns/ax12_1_info ne passe jamais sur Foxglove
<img width="824" height="587" alt="image" src="https://github.com/user-attachments/assets/0a5690a9-688c-41e0-b23e-0a17bcb43955" />

L'envoi est désactivé côté ESP32

<img width="865" height="384" alt="image" src="https://github.com/user-attachments/assets/6dab0099-750f-49d9-9d61-c9f9cb6b669b" />
Je me suis en fait trompé de sens de l'égalité ^^"

Je vérifiais s'il y avait une erreur dans le passé, au lieu de vérifier si le timeout de l'erreur est dans le futur (et donc que l'erreur est toujours d'actualité)

Fixé dans https://github.com/VictorDubois/krabi/commit/cc2f958bc3c08a2fc9d71c6109aa547273ea7d36


# Mesurer la tension de la batterie

Je suis en train de recompiler, le broker n'est pas utilisable => je vais lire la tension batterie à la main

[La tension de la batterie se lit en millivolts ici](https://github.com/VictorDubois/CanStruct/blob/main/can_structs.h#L152)

Le message est [AnalogSensors](https://github.com/VictorDubois/CanStruct/blob/main/can_structs.h#L61C1-L62C1) : 60 (décimal) = 3C (hexa)

```
candump can0 | grep 03C

  can0  03C   [8]  00 00 2F 20 00 00 00 00
  can0  03C   [8]  00 00 2F 20 00 00 00 00
  can0  03C   [8]  00 00 2F 20 00 00 00 00
[...]
```

int16_t battery_power_mV; // 2 bytes => 00 00 => 0mV

int16_t battery_elec_mV;  // 2 bytes => 2F 20 => 12064mV => 12.06V

<img width="663" height="116" alt="image" src="https://github.com/user-attachments/assets/9fbee5fa-6852-46fa-9cc6-53297d2a387e" />

Ça va, j'ai encore de la marge :)

# Injecter des données

cansend can0 <can_id>#{data}


Exemple, pour injecter directement des commandes aux moteurs C610 :

[can_id 0x200 = 512](https://github.com/VictorDubois/CanStruct/blob/main/can_structs.h#L68C9-L68C29)

[Structure](https://github.com/VictorDubois/CanStruct/blob/main/can_structs.h#L305)

Si on veut envoyer 1A sur chacun des moteurs, ça donne :
16384/20 = 820 => 0x334

Ça donne donc :
`cansend can0 200#0334033400000000`

(Bon, j'écris ce paragraphe depuis chez moi, je n'ai pas testé, à prendre avec des pincettes :p)