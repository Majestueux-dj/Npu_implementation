# 3. HarDNet sur le NPU

Une fois le modèle converti, restait à voir s'il passait sur le NPU, à quelle vitesse, et si le
câble était bien détecté.

## La vitesse

Copie des modèles sur la carte, depuis le PC :

```bash
scp ~/workspace/convert_model/hardnet_simdata_tf/*.tflite root@<IP_CARTE>:/root/project/convert_model/
```

Puis, dans le conteneur `npu` :

```bash
cd /project
BM=/project/npu_build/build_vxd/_deps/tensorflow-build/tools/benchmark/benchmark_model
USE_GPU_INFERENCE=0 $BM --graph=convert_model/hardnet_simdata_1024_512_integer_quant.tflite \
  --external_delegate_path=npu_build/build_vxd/libvx_delegate.so --num_runs=10
```

| | Processeur (ONNX Runtime) | NPU |
|---|---|---|
| Temps par image | 16,4 s | 0,26 s |
| Images par seconde | 0,06 | 3,8 |

Au lancement, deux messages `ERROR: Int64 … is not supported` s'affichent, mais le programme
continue. Ils viennent de la dernière couche, `ArgMax`, qui sort des entiers 64 bits. Le NPU ne les
gère pas, donc cette couche tourne sur le processeur. Le reste du modèle tourne sur le NPU.

## Le démarrage

Au début, la première image prenait 4 minutes 20, à chaque lancement. C'est le temps que met le
pilote pour compiler le modèle, et il recommençait à chaque fois. Deux variables d'environnement
lui permettent de garder cette compilation dans un dossier :

```bash
mkdir -p /project/npu_cache
VIV_VX_ENABLE_CACHE_GRAPH_BINARY=1 VIV_VX_CACHE_BINARY_GRAPH_DIR=/project/npu_cache USE_GPU_INFERENCE=0 \
  $BM --graph=convert_model/hardnet_simdata_1024_512_integer_quant.tflite \
      --external_delegate_path=npu_build/build_vxd/libvx_delegate.so --num_runs=10
```

| | Sans cache | Avec cache |
|---|---|---|
| Démarrage | 4 min 20 | 1,4 s |
| Temps par image | 0,26 s | 0,26 s |

Quand on change de modèle, le premier lancement recompile.

## Le résultat en images

Pour voir ce que détecte le modèle, le script Python d'exemple a été adapté à HarDNet. Il colore
le résultat : noir pour le fond, bleu pour la colonne d'eau, rouge pour le câble. Il utilise
`ai-edge-litert`, car `tflite_runtime` n'existe pas pour Python 3.12.

```bash
apt install -y python3-pip
pip install --break-system-packages ai-edge-litert opencv-python-headless
cd /project
python3 infer_hardnet_npu.py images_waterfall/waterfall_0000.png
```

Le script écrit `output_data.jpg` (le masque) et `segmented_output.jpg` (le masque sur l'image).

![Masque produit par le NPU](img/npu_waterfall_0000_masque.jpg)

*Le masque produit par le NPU, image `waterfall_0000`.*

![Masque superposé à l'image sonar](img/npu_waterfall_0000_superpose.jpg)

*Le même masque, posé sur l'image sonar.*

On retrouve bien le câble en rouge, à droite, là où on le voit sur l'image sonar. La colonne
d'eau est en bleu au centre.
