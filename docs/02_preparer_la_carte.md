# 1. Préparer la carte

La carte tourne sous une Debian fournie par SolidRun, pas sous l'image officielle de NXP. Avant
d'installer quoi que ce soit, on a donc regardé ce qui était déjà là pour le NPU.

## Ce qui était déjà installé

Sur la carte, hors conteneur :

```bash
uname -a
ls -l /dev/galcore
dmesg | grep -i -E "galcore|npu"
find / -name "libOpenVX*" 2>/dev/null
cat /etc/os-release
```

| Vérification | Résultat |
|---|---|
| Système | Debian 12, noyau NXP 6.6.52 |
| Pilote du NPU (`galcore`) | présent, version 6.4.11 |
| Accès au NPU (`/dev/galcore`) | présent |
| Bibliothèques OpenVX, TIM-VX, TensorFlow Lite | absentes |

Le pilote était bien là, mais il manquait toutes les bibliothèques pour s'en servir.

## La version de la glibc

NXP fournit les bibliothèques qui vont avec ce pilote, mais elles demandent au moins la glibc 2.38.

| Système | Version de la glibc | Les bibliothèques NXP fonctionnent ? |
|---|---|---|
| La carte (Debian 12) | 2.36 | non |
| Le conteneur ROS `project_ros` (Ubuntu 22.04, Humble) | 2.35 | non |
| Ubuntu 24.04 | 2.39 | oui |

Ni la carte ni le conteneur ROS ne l'ont. Et comme ROS 2 Humble ne tourne que sur Ubuntu 22.04, on
ne pouvait pas mettre à jour le conteneur ROS.

## Un second conteneur pour le NPU

On a laissé la chaîne ROS dans `project_ros`, et créé à côté un second conteneur, `npu`, sous
Ubuntu 24.04. Les deux partagent le dossier `/project`.

```mermaid
flowchart LR
    subgraph R["project_ros (Humble, Ubuntu 22.04)"]
        N["nœuds ROS"]
    end
    subgraph P["npu (Ubuntu 24.04)"]
        T["TensorFlow Lite + NPU"]
    end
    N -->|image| T
    T -->|masque| N
```

```bash
docker run -it --name npu --device /dev/galcore -v /root/project:/project ubuntu:24.04 bash
```

`--device /dev/galcore` donne au conteneur l'accès au NPU. Dans les commandes, `<IP_CARTE>` est
l'adresse IP de la carte.

## Installer les logiciels du NPU

Toutes les briques viennent de la même version NXP que le noyau de la carte, `lf-6.6.52_2.2.0`.

| Brique | Version | Comment |
|---|---|---|
| Bibliothèques NXP (OpenVX) | 6.4.11.p2.10 | archive NXP copiée dans `/usr/lib` |
| TIM-VX | 1.2.2 | compilé sur la carte |
| TensorFlow Lite | 2.16.2 | compilé sur la carte |
| vx_delegate | 2.16.2 | compilé sur la carte |

### Les bibliothèques NXP

L'archive NXP se télécharge et s'extrait sur le PC, puis on l'envoie sur la carte :

```bash
mkdir -p ~/workspace/npu && cd ~/workspace/npu
wget https://www.nxp.com/lgfiles/NMG/MAD/YOCTO/imx-gpu-viv-6.4.11.p2.10-aarch64-accdd64.bin
sha256sum imx-gpu-viv-6.4.11.p2.10-aarch64-accdd64.bin
# attendu : 8108fd146de6986486f34860227511a5101b31072b99cd78ae38afba8939fd4e
chmod +x imx-gpu-viv-6.4.11.p2.10-aarch64-accdd64.bin
./imx-gpu-viv-6.4.11.p2.10-aarch64-accdd64.bin --auto-accept
scp -r imx-gpu-viv-6.4.11.p2.10-aarch64-accdd64/gpu-core root@<IP_CARTE>:/root/project/npu_gpu-core
```

Ensuite, dans le conteneur `npu`, on copie les bibliothèques dans `/usr/lib` :

```bash
cd /project/npu_gpu-core/usr/lib
cp -a libOpenVX.so* libOpenVXU.so libVSC.so libArchModelSw.so libNNArchPerf.so libOvx*.so libCLC.so libGLSLC.so libSPIRV_viv.so /usr/lib/
cp -a mx8mp/*.so /usr/lib/
cp -a wayland/libGAL.so /usr/lib/
cp -r /project/npu_gpu-core/usr/include/VX /usr/include/
cd /usr/lib
rm libOpenVX.so libOpenVX.so.1
ln -s libOpenVX.so.1.3.0 libOpenVX.so.1
ln -s libOpenVX.so.1 libOpenVX.so
ldconfig
```

Les lignes `rm` et `ln` refont les liens symboliques, que `scp -r` avait remplacés par des copies.

Pour vérifier, un petit programme C ouvre le NPU et affiche son nom. Il a bien répondu
`implementation=Vivante`.

### TIM-VX, TensorFlow Lite et le delegate

Ces trois briques se compilent sur la carte, dans le conteneur `npu` :

```bash
apt install -y git cmake python3 wget build-essential
mkdir -p /project/npu_build && cd /project/npu_build
git clone --depth 1 -b lf-6.6.52_2.2.0 https://github.com/nxp-imx/tim-vx-imx.git
git clone --depth 1 -b lf-6.6.52_2.2.0 https://github.com/nxp-imx/tflite-vx-delegate-imx.git
git clone --depth 1 -b lf-6.6.52_2.2.0 https://github.com/nxp-imx/tensorflow-imx.git

cp -r /project/npu_gpu-core/usr/include/CL /project/npu_gpu-core/usr/include/KHR /usr/include/
cmake -S tim-vx-imx -B build_timvx -DCONFIG=YOCTO -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/tim-vx
cmake --build build_timvx -j4
cmake --install build_timvx

cmake -S tflite-vx-delegate-imx -B build_vxd -DCMAKE_BUILD_TYPE=Release \
  -DFETCHCONTENT_SOURCE_DIR_TENSORFLOW=/project/npu_build/tensorflow-imx \
  -DTIM_VX_INSTALL=/opt/tim-vx
nohup cmake --build build_vxd -j4 --target vx_delegate benchmark_model > build_vxd.log 2>&1 &
```

| Option | Rôle |
|---|---|
| `-DCONFIG=YOCTO` | TIM-VX cherche les bibliothèques NXP dans `/usr/lib` |
| `FETCHCONTENT_SOURCE_DIR_TENSORFLOW` | utilise la version NXP de TensorFlow |
| `nohup … &` | la compilation continue si la connexion SSH se coupe |

La compilation donne `/project/npu_build/build_vxd/libvx_delegate.so` et l'outil `benchmark_model`.

## Test avec un modèle d'exemple

Avant de passer à HarDNet, on a testé avec un modèle déjà prêt pour ce NPU (`modele_inference/`).
En cas de problème avec HarDNet, l'installation serait ainsi déjà mise hors de cause.

Le modèle a tourné avec `benchmark_model`, une fois sur le processeur et une fois sur le NPU :

```bash
cd /project
BM=/project/npu_build/build_vxd/_deps/tensorflow-build/tools/benchmark/benchmark_model
$BM --graph=modele_inference/yolo26s-sem-cityscape-1024_int8.tflite --num_threads=4 --num_runs=10
USE_GPU_INFERENCE=0 $BM --graph=modele_inference/yolo26s-sem-cityscape-1024_int8.tflite \
  --external_delegate_path=npu_build/build_vxd/libvx_delegate.so --num_runs=10
```

La deuxième commande utilise le delegate du NPU. `USE_GPU_INFERENCE=0` demande au pilote
d'utiliser le NPU et pas le GPU.

| | Processeur (4 cœurs) | NPU |
|---|---|---|
| Temps par image | 2,01 s | 0,72 s |
