# 9. Bilan

## Ce qui a été fait

La détection du câble tourne sur le NPU de la carte, dans la chaîne ROS 2 Jazzy.

| Étape | Temps par image | Gain |
|---|---|---|
| Processeur de la carte (ONNX Runtime) | 16,4 s | |
| NPU dans la chaîne ROS | 303 ms | 54 fois plus rapide |
| Image envoyée en int8 | 265 ms | −13 % |
| Modèle quantifié par tenseur | 174 ms | −34 % |

Entre 303 et 174 ms, le temps baisse de 43 %. La chaîne passe de 3,3 à 5,7 images par seconde.

## Ce qu'on retient

Sur ce NPU, le mode par tenseur est plus rapide. En mode par canal, le pilote ajoute une opération
après chaque convolution.

Le NPU n'a que 254 Ko de mémoire interne et échange beaucoup de données avec la DDR. Réduire ce
trafic a réduit le temps.
