# 2. Convertir le modèle

Le modèle `hardnet_simdata_1024_512.onnx` est un fichier ONNX en float32. Le NPU, lui, attend du
TensorFlow Lite et n'est rapide qu'en int8. Il fallait donc le convertir.

La conversion est faite sur le PC à cause de la mémoire.

## Le chemin de la conversion

```mermaid
flowchart LR
    A["HarDNet ONNX<br/>float32"] -->|onnx2tf| B["Modèle TensorFlow"]
    B -->|"+ 70 images de calibration"| C["HarDNet TFLite<br/>int8"]
    C --> D["Carte, NPU"]
```

La conversion passe par onnx2tf, avec TensorFlow 2.16.2, la même version que TensorFlow Lite sur
la carte. L'environnement conda :

```bash
source ~/anaconda3/bin/activate
conda create -n model_convert python=3.11 -y
conda activate model_convert
pip install --no-cache-dir "tensorflow==2.16.2" "tf_keras==2.16.0" "numpy<2" \
  onnx==1.16.2 onnxruntime==1.18.1 onnxsim==0.4.36 onnx_graphsurgeon \
  sng4onnx simple_onnx_processing_tools psutil opencv-python-headless onnx2tf==1.22.3
```

## La calibration

La calibration se fait avec les 70 images de `images_waterfall`, préparées comme dans le nœud ROS.
Depuis `workspace`, dans l'environnement `model_convert` :

```bash
cd ~/workspace
python convert_model/make_sample_data.py tache_30/images_waterfall
python convert_model/prepare_calib.py tache_30/images_waterfall
```

Les deux scripts ont été écrits pour cette étape. `prepare_calib.py` crée `calib.npy`, le fichier de
calibration avec les 70 images. `make_sample_data.py` crée un fichier qu'onnx2tf veut télécharger au
démarrage. Le lien de téléchargement ne fonctionne plus, et ce fichier n'a pas d'effet sur le modèle.

Et enfin la conversion :

```bash
onnx2tf -i updates/model/hardnet_simdata_1024_512.onnx -o convert_model/hardnet_simdata_tf \
        -ois x:1,3,512,1024 -oiqt -cind x calib.npy "[[[[0,0,0]]]]" "[[[[1,1,1]]]]"
```

| Option | Rôle |
|---|---|
| `-ois x:1,3,512,1024` | fixe la taille de l'image, car le NPU demande une taille fixe |
| `-oiqt` | produit les versions int8 |
| `-cind x calib.npy …` | calibre avec les 70 images, déjà préparées |

## Ce que la conversion a produit

onnx2tf a produit sept fichiers :

| Fichier | Calcul | Entrée | Taille | Utilisé |
|---|---|---|---|---|
| `float32` | float32 | float32 | 16 Mo | référence sur le PC |
| `float16` | float16 | float32 | 8,3 Mo | non |
| `dynamic_range_quant` | poids int8, calcul float | float32 | 4,2 Mo | non |
| `integer_quant` | int8 | float32 | 4,3 Mo | version initiale utilisée |
| `full_integer_quant` | int8 | int8 | 4,3 Mo | utilisé à la fin |
| `integer_quant_with_int16_act` | int8 et int16 | float32 | 4,3 Mo | non |
| `full_integer_quant_with_int16_act` | int8 et int16 | int16 | 4,3 Mo | non |
