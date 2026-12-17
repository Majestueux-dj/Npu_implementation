# 8. Quantifier par tenseur

Les convolutions étaient quantifiées par canal, le mode par défaut d'onnx2tf. Pour vérifier le lien
avec les 70 opérations « BatchNorm », on a reconverti le modèle en mode par tenseur.

## Pourquoi le mode par canal coûte cher ici

Après chaque convolution, le résultat est ramené en int8 avec un facteur.

En mode par tenseur, il y a un seul facteur pour toute la couche. L'unité de convolution l'applique
directement à la fin de son calcul.

En mode par canal, il y a un facteur par canal. Le pilote fait alors deux étapes :

1. la convolution écrit son résultat en float16 dans la DDR ;
2. une opération « BatchNorm » relit ce résultat, applique le facteur de chaque canal, et écrit le
   résultat en int8 dans la DDR.

Le pilote utilise le programme prévu pour les couches BatchNorm, car le calcul est le même. C'est
pour cela que ces opérations portent ce nom dans le profil.

```mermaid
flowchart TB
    subgraph C["Par canal"]
        C1["Convolution"] -->|"float16, via la DDR"| C2["« BatchNorm »<br/>facteur par canal"]
        C2 -->|"int8, via la DDR"| C3["Couche suivante"]
    end
    subgraph T["Par tenseur"]
        T1["Convolution<br/>facteur appliqué directement"] -->|"int8, via la DDR"| T3["Couche suivante"]
    end
```

On n'a pas trouvé de documentation NXP là-dessus. C'est une déduction à partir du profil : 70
opérations « BatchNorm » en mode par canal, une par convolution, et plus aucune en mode par tenseur.

## La reconversion

Même modèle ONNX, mêmes images de calibration. Seule l'option `-qt per-tensor` s'ajoute :

```bash
onnx2tf -i updates/model/hardnet_simdata_1024_512.onnx -o convert_model/hardnet_simdata_tf_per_tensor \
        -ois x:1,3,512,1024 -oiqt -qt per-tensor -cind x calib.npy "[[[[0,0,0]]]]" "[[[[1,1,1]]]]"
```

Le fichier sort avec le même nom que l'ancien, d'où le renommage à la copie sur la carte :

```bash
scp convert_model/hardnet_simdata_tf_per_tensor/hardnet_simdata_1024_512_full_integer_quant.tflite \
    root@<IP_CARTE>:/root/project/convert_model/hardnet_per_tensor_int8.tflite
```

L'entrée et la sortie n'ont pas changé, donc le nœud non plus. On relance juste le serveur avec
le nouveau modèle :

```bash
python3 npu_server.py --model /project/convert_model/hardnet_per_tensor_int8.tflite
```

## La précision

Le mode par tenseur est réputé un peu moins précis. Les deux modèles int8 ont donc été comparés au
modèle float32 sur les 70 images, sur le PC :

```bash
python optimisation/compare_precision.py tache_30/images_waterfall \
  convert_model/hardnet_simdata_tf/hardnet_simdata_1024_512_float32.tflite \
  convert_model/hardnet_simdata_tf/hardnet_simdata_1024_512_full_integer_quant.tflite \
  convert_model/hardnet_simdata_tf_per_tensor/hardnet_simdata_1024_512_full_integer_quant.tflite
```

| Comparé au modèle float32 | Par canal | Par tenseur |
|---|---|---|
| Recouvrement du câble | 99,1 % | 98,2 % |
| Moins bonne image | 98,1 % | 96,4 % |
| Écart moyen de position du câble | 0,37 pixel | 0,35 pixel |
| Lignes où le câble n'est pas trouvé (sur 30 678) | 3 | 44 |

Le recouvrement perd environ 1 point, mais la position du câble ne bouge pas. À noter que ces 70
images sont aussi celles de la calibration.

## Le temps

Premier essai sur une image, avec `infer_hardnet_npu_pt.py`. Le premier lancement sert à compiler,
c'est le second qui donne le vrai temps.

```bash
cd /project
python3 infer_hardnet_npu_pt.py images_waterfall/waterfall_0000.png
```

| | Par canal | Par tenseur |
|---|---|---|
| Script de test, une image | 253 ms | 159 à 171 ms |
| Chaîne ROS complète (440 images) | 265 ms | 174 ms |

Dans la chaîne, on passe de 265 à 174 ms par image.

## La vérification par le profil

Et le profil, refait avec le nouveau modèle :

```bash
cd /project
python3 infer_hardnet_npu_profil_pt.py images_waterfall/waterfall_0000.png > profil_npu_pt.log 2>&1
```

| Par image | Par canal | Par tenseur |
|---|---|---|
| Opérations « BatchNorm » | 70, soit 108 ms | 0 |
| Lu dans la DDR | 582 Mo | 361 Mo |
| Écrit dans la DDR | 321 Mo | 113 Mo |
| Trafic DDR total | 903 Mo | 474 Mo |

Les opérations « BatchNorm » ont bien disparu, et le trafic avec la DDR a presque été divisé par
deux.

Le total du profil passe en revanche de 393 à 580 ms. Le pilote découpe maintenant les
convolutions en 2 349 opérations au lieu de 816, et le profil ajoute un petit délai à chacune. Ce
total ne reflète donc plus le temps réel. La raison de ce découpage reste à trouver.

## Dans la chaîne

![Détection avec le modèle par tenseur](img/overlay_par_tenseur.png)

*Le même passage du sonar, avec le modèle par tenseur.*

La colonne d'eau et le câble sont au même endroit qu'avec l'ancien modèle.

Avec les deux modèles, le début des parties obliques du câble n'est pas détecté dans la chaîne. On
a donc repris l'image `waterfall_0000`, qui a une partie oblique, avec le float32 sur le PC et les
deux int8 sur le NPU. Les trois la détectent en entier. La différence vient donc de l'image reçue dans la chaîne ROS,
pas de la quantification.
