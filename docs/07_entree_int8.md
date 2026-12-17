# 6. Envoyer l'image en int8

Pour gagner du temps, on a d'abord suivi le trajet de l'image, du nœud jusqu'au NPU.

## Le trajet de l'image

```mermaid
flowchart LR
    A["Image waterfall<br/>pixels 0 à 255"] -->|"nœud : x / 127,5 − 1"| B["float32<br/>ordre NCHW"]
    B -->|"socket, 6,3 Mo"| C["serveur :<br/>remise en ordre NHWC"]
    C --> D["NPU : conversion<br/>en int8"]
    D --> E["calcul int8"]
```

Le nœud convertit l'image en float32, le serveur change l'ordre des données en Python, puis la
première couche du modèle la remet en int8.

## Le changement

La conversion avait aussi produit `full_integer_quant`, qui prend directement une image en int8,
dans l'ordre NHWC. Le nœud fait donc maintenant la conversion en int8 lui-même, et envoie l'image
déjà dans le bon ordre. Le serveur n'a plus rien à réorganiser.

## La conversion dans le nœud

La valeur à envoyer pour un pixel `p` est :

> q = arrondi((p / 127,5 − 1) × 128), limité entre −128 et 127

Comme un pixel n'a que 256 valeurs possibles, le nœud calcule ces 256 résultats au démarrage et
les garde dans une table. Ensuite, pour chaque pixel, il lit la table.

| Pixel | Valeur envoyée |
|---|---|
| 0 | −128 |
| 64 | −64 |
| 255 | 127 |

Avant de toucher au nœud, on a testé l'idée sur une image avec `infer_hardnet_npu_test.py`. C'est une
copie de `infer_hardnet_npu.py` qui charge `full_integer_quant` et lui donne l'image en int8. Dans
le conteneur `jazzy` :

```bash
cd /project
python3 infer_hardnet_npu_test.py images_waterfall/waterfall_0000.png
```

Le résultat est le même, au pixel près, qu'avec `integer_quant`.

## Les fichiers modifiés

| Fichier | Changement |
|---|---|
| `npu_client_engine.hpp` et `.cpp` | tampon d'entrée en `int8_t`, un octet par valeur |
| `cable_detector_ai.cpp` | `preprocess()` remplit l'image en int8 et en NHWC, avec la table |
| `npu_server.py` | modèle `full_integer_quant`, plus de remise en ordre |

Il reste à recompiler le paquet et à relancer le serveur avec le nouveau modèle :

```bash
cd /project/ros2_ws_jazzy
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install --packages-select cable_detection_ai
cd /project
python3 npu_server.py --model /project/convert_model/hardnet_simdata_1024_512_full_integer_quant.tflite
```

## Le résultat

| | Avant | Après |
|---|---|---|
| Données envoyées par image | 6,3 Mo | 1,6 Mo |
| Temps du serveur par image | 300 ms | 265 ms |

L'image envoyée est quatre fois plus légère, chaque valeur passant de 4 octets à 1. On gagne
35 ms par image.

![Détection avec l'entrée int8](img/overlay_par_canal.png)

*La détection avec l'image envoyée en int8.*
