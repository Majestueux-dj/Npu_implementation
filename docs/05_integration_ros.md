# 4. Brancher le NPU sur ROS

Sur la Jetson, le nœud `cable_detection_ai` fait tourner le modèle avec TensorRT. Sur la carte,
c'est le NPU qui s'occupe de faire tourner le modèle. Il a donc fallu modifier le nœud pour
qu'il envoie l'image au NPU. Le reste du nœud n'a pas changé.

## Un serveur pour le NPU

Le souci, c'est que le nœud tourne dans `project_ros`, sous Humble, et que les bibliothèques du
NPU n'y fonctionnent pas. Il ne pouvait donc pas utiliser le NPU lui-même.

D'où l'idée d'un petit serveur Python, `npu_server.py`, qui tourne dans le conteneur `npu`. Il
charge le modèle au démarrage et attend les images. Côté nœud, un client C++, `NpuClientEngine`,
lui envoie chaque image et récupère le résultat.

L'image passe par un socket Unix, `/project/npu.sock`, placé dans le dossier partagé par les deux
conteneurs.

```mermaid
flowchart LR
    subgraph R["project_ros (Humble)"]
        N["cable_detection_ai"] --- C["NpuClientEngine"]
    end
    subgraph P["npu (Ubuntu 24.04)"]
        S["npu_server.py"] --> T["TFLite + NPU"]
    end
    C -->|"image, 6,3 Mo"| S
    S -->|"masque, 2,1 Mo"| C
```

## Les changements dans le paquet

Tout a été fait sur une copie du paquet. Le code d'origine n'a pas été touché.

| Fichier | Changement |
|---|---|
| `npu_client_engine.cpp` et `.hpp` | nouveaux : le client du serveur |
| `trt_engine.cpp` et `.hpp` | supprimés |
| `cable_detector_ai.cpp` et `.hpp` | `TrtEngine` remplacé par `NpuClientEngine` |
| `CMakeLists.txt` | CUDA et TensorRT retirés |
| `config/params.yaml` | `engine_path` donne maintenant le chemin du socket |

Le client a les mêmes fonctions que l'ancien moteur TensorRT. La préparation de l'image, le calcul
de la position du câble et la publication n'ont pas changé.

## L'échange entre le nœud et le serveur

À la connexion, le serveur indique la taille de l'image qu'il attend et celle du résultat qu'il
renvoie. Ensuite, pour chaque image :

1. le nœud prépare l'image et l'envoie en float32, dans l'ordre NCHW ;
2. le serveur la remet dans l'ordre NHWC attendu par le modèle ;
3. le NPU calcule ;
4. le serveur renvoie le masque, un entier par pixel.

Si le serveur redémarre, le client se reconnecte seul.

## Lancer la chaîne

Sur la carte, dans le conteneur `npu` :

```bash
cd /project
python3 npu_server.py
```

Dans `project_ros`, un terminal par nœud :

```bash
ros2 launch sidescan_processing sidescan_processing.launch.py
ros2 launch cable_detection_ai cable_detection_ai.launch.py
ros2 launch cable_tracker cable_tracker.launch.py
```

Sur le PC, le bag du sonar est joué depuis le conteneur Humble. Le conteneur se lance avec le
script du dossier `ros2_ws_gui`, et chaque terminal doit sourcer ROS :

```bash
cd ~/workspace/ros2_ws_gui && ./docker/run_humble.sh
source /opt/ros/humble/setup.bash
source /ws/install/setup.bash
```

```bash
ros2 bag play /projet/tache_30/rosbag_sim_reference_2026-11-30/sim_reference_2026-11-30 \
  --topics /unity_simulation/side_scan_data --start-offset 492 --disable-keyboard-controls
```

Pour voir la détection, dans un autre terminal du conteneur, on lance `rqt_image_view` et on choisit
`/cable_detector_ai/overlay` :

```bash
ros2 run rqt_image_view rqt_image_view
```

Avec la chaîne complète, le temps de détection est de 303 ms par image.
