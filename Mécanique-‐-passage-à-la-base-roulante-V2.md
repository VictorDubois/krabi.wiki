# Modélisation (V1)

[Modélisation de la base V1 disponible ici](https://cad.onshape.com/documents?column=modifiedAt&nodeId=60fce197461164e9dad5979f&resourceType=folder&sortOrder=desc)

# Base roulante

On voudrait faire une deuxième base roulante. L'actuelle date de la coupe 2017 (merci Cyril !). ça permettrait notamment de passer sur une base en métal.

On a une paire de moteur Maxon similaire aux actuels disponible, donc on resterait sur un concept assez similaire : 4 roues alignées, deux pour la propulsion à l'intérieur, deux pour l'odométrie à l'extérieur. Et les moteurs de part à d'autre, entraînant les roues motrices par courroies (les moteurs sont beaucoup trop longs pour du direct drive). Les roues codeuses doivent être en contact avec le sol en permanence, donc elles doivent pouvoir descendre par rapport à la plaque, soit par un pivot (comme actuellement), soit par une liaison glissière.

Critères d'optimisation :
- Plus les roues sont écartées, mieux c'est (surtout les roues codeuses)
- Plus la base roulante est compacte, mieux c'est. Ça permet d'optimiser le reste au règlement de l'année.

## Matériel de l'ancienne (V1)
- [Roue pour codeur](http://www.robotshop.com/eu/fr/roue-aluminium-68mm.html)
- [Moyeu](http://www.robotshop.com/eu/fr/moyeu-aluminium-6mm.html)
- [Roue de propulsion](http://www.robotshop.com/eu/fr/rb-ban-91-roue-orange.html) [fabricant](https://banebots.com/wheels/t40-wheels-hubs/)
- [Axes pour les roues de propulsion](https://fr.aliexpress.com/item/Free-Shipping-4pcs-linear-shaft-6mm-200mm-long-harden-linear-rod-round-shaft-chrome-plated-for/32357896581.html?spm=2114.06010108.3.153.wGMIet&ws_ab_test=searchweb0_0,searchweb201602_3_10065_10056_10068_10055_10054_10069_10059_10078_10079_10073_10017_10080_10070_10082_10081_421_420_10060_10061_10052_10062_10053_10050_10051,searchweb201603_1&btsid=fd4ae299-c00d-4dd0-b6cb-1ced365a86b7)
- [Palier pour l'axe des roues motrices](http://www.gotronic.fr/art-palier-a-roulements-axe-6mm-11799.htm)
- [Bille folle](http://ssl.rs-particuliers.com/WebCatalog/Bille_porteuse_ALWAYSE_19mm__tige-687635.aspx)
- [Courroie](http://www.ebay.com/itm/252551495403?var=551458827928) [roue dentée 3mm](http://www.ebay.com/itm/182267071595) [roue dentée 6mm](http://www.ebay.com/itm/321861479793) (les liens sont morts, je crois que c'étaient des courroies GT2)
- [Colliers pour l'axe moteur](http://ssl.rs-particuliers.com/WebCatalog/Collier_Huco__6mm__Une_piece-6918042.aspx)

## État actuel (2023)
En cours de modélisation
![Krabos (1)](https://user-images.githubusercontent.com/17141830/218284534-cf4cf77e-402e-45b0-8a8f-f65b224ae8ac.PNG)

## Matériel envisagé pour la nouvelle (V2)
### Moteurs
On a des Maxon 18V 20W (RE25 je pense)

### Codeurs
Les codeurs de sont plus dispo, et sont assez volumineux. On aimerait passer sur des codeurs plus petits et précis, comme des [AMT10E](https://www.cuidevices.com/amt-modular-encoders) [en stock](https://www.digikey.fr/en/products/detail/cui-devices/AMT10E2-V/13580220?utm_source=oemsecrets&utm_medium=aggregator&utm_campaign=buynow). Le soucis est qu'ils n'ont pas de roulements ni d'axes. Donc il faut faire un support de roue avec deux roulements à billes.

### Roues pour codeurs
Il faut pouvoir connaître précisément l'entraxe des roues codeuses. Un contact ponctuel est donc pas mal. Celles qu'on a actuellement sont pas mal pour ça, mais elles sont assez larges, surtout avec leur hub.
Certaines équipes utilisent des joints, mais avec parfois de mauvaises expériences avec des joints qui sautent dès qu'il y a un effort latéral.

### Courroie
Les courroies actuelles sautent parfois des pas, lorsqu'on pousse les moteurs dans leurs retranchements. Apparemment les courroies actuelles sont plutôt prévues pour de la transmission de position (genre imprimante 3D), et il est plutôt conseillé d'utiliser des courroies de transmission de puissance T5, comme [celles là](https://fr.aliexpress.com/item/32284005342.html?spm=a2g0o.cart.0.0.1b49378dcdrcVM&mp=1&gatewayAdapt=glo2fra), avec les [poulies associées](https://fr.aliexpress.com/item/4000182332109.html?spm=a2g0o.cart.0.0.1b49378dcdrcVM&mp=1&gatewayAdapt=glo2fra)

### Billes folles
La fixation actuelle est nulle. Si on pouvait trouver des billes folles plus petites, ce serait pas mal.

### Colliers d'axe moteur
Ils ne servent à rien apparemment. Et au lab on a de quoi installer des circlips

### Roues de propulsion
Les roues actuelles ne sont pas limitantes pour l'instant. Il faut voir de quel diamètre on a besoin.

### Protection des roues codeuses
Il faut que les roues codeuses soient protégées. Par exemple en ayant une bordure de la plaque de base qui les entoure.

### Roulements dans les coins
Pour éviter que le robot ne se coince, il faut que tous les coins de la base roulante soient munis de roulements. Donc par exemple un trou fileté dans la plaque.