# 5. Passer à ROS 2 Jazzy

Jazzy tourne sur Ubuntu 24.04, comme le conteneur `npu`. En passant la chaîne sous Jazzy, ROS et
le NPU peuvent donc tourner dans le même conteneur.

| | Humble | Jazzy |
|---|---|---|
| Système | Ubuntu 22.04 | Ubuntu 24.04 |
| glibc | 2.35 | 2.39 |
| Conteneurs | deux : `project_ros` et `npu` | un seul : `jazzy` |

La version Humble a été gardée telle quelle, pour pouvoir comparer.

## Créer le conteneur

Le conteneur `npu` avait déjà tout ce qu'il faut pour le NPU. On l'a enregistré en image Docker,
et le conteneur `jazzy` part de cette image :

```bash
docker commit npu npu_base:2026-12-14
docker run -dit --name jazzy \
  --network host --ipc host \
  --device /dev/galcore \
  -v /root/project:/project \
  npu_base:2026-12-14 bash
echo "alias jazzy='docker start jazzy >/dev/null; docker exec -it jazzy bash'" >> ~/.bashrc
source ~/.bashrc
```

La commande `jazzy` ouvre un terminal dans le conteneur.

| Option | Rôle |
|---|---|
| `--network host` | les nœuds sont visibles depuis le PC |
| `--ipc host` | le conteneur utilise la mémoire partagée de la carte, au lieu de 64 Mo par défaut |
| `--device /dev/galcore` | accès au NPU |

Installation de ROS 2 Jazzy et des dépendances de la chaîne, dans `jazzy` :

```bash
apt update && apt install -y curl software-properties-common locales
add-apt-repository -y universe
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo $VERSION_CODENAME)_all.deb"
dpkg -i /tmp/ros2-apt-source.deb
apt update
apt install -y ros-jazzy-ros-base ros-dev-tools \
  ros-jazzy-cv-bridge ros-jazzy-image-transport \
  libopencv-dev libeigen3-dev
```

## Compiler la chaîne

Les sources de la chaîne sont copiées dans `/project/ros2_ws_jazzy`, puis compilées :

```bash
mkdir -p /project/ros2_ws_jazzy
cp -r /project/ros2_ws_sss_sim/src /project/ros2_ws_jazzy/
cd /project/ros2_ws_jazzy
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install 2>&1 | tee build.log
```

Une seule erreur à la compilation :

```
fatal error: cv_bridge/cv_bridge.h: No such file or directory
```

Sous Jazzy, ce fichier s'appelle `cv_bridge.hpp`. Il suffit de changer la ligne dans deux fichiers :

```cpp
#include <cv_bridge/cv_bridge.hpp>
```

| Fichier | Ligne |
|---|---|
| `cable_detection_ai/src/cable_detector_ai.cpp` | 23 |
| `sidescan_processing/src/waterfall_node.cpp` | 23 |

Après ça, tout compile.

## Lancer la chaîne

Le serveur NPU et les nœuds tournent dans le conteneur `jazzy`, un terminal par commande :

```bash
cd /project
python3 npu_server.py
```

```bash
source /opt/ros/jazzy/setup.bash
source /project/ros2_ws_jazzy/install/setup.bash
ros2 launch sidescan_processing sidescan_processing.launch.py
```

```bash
source /opt/ros/jazzy/setup.bash
source /project/ros2_ws_jazzy/install/setup.bash
ros2 launch cable_detection_ai cable_detection_ai.launch.py
```

```bash
source /opt/ros/jazzy/setup.bash
source /project/ros2_ws_jazzy/install/setup.bash
ros2 launch cable_tracker cable_tracker.launch.py
```

Le serveur doit être lancé avant le nœud `cable_detection_ai`. Le bag est toujours joué depuis le
PC, sous Humble, et la carte sous Jazzy le reçoit sans problème.

![Serveur NPU sous Jazzy](img/serveur_jazzy_300ms.png)

*Le serveur NPU sous Jazzy : environ 300 ms par image.*

| | Humble, deux conteneurs | Jazzy, un conteneur |
|---|---|---|
| Temps du serveur par image | 300 à 308 ms | 299 à 303 ms |
