# Détection du câble sur le NPU

Cette documentation est la troisième partie du travail. La première décrit l'installation de la
carte (documentation HUMMINGBOARD 8P EDGE AI). La deuxième décrit la prise en main de la chaîne
ROS 2 (documentation PRISE EN MAIN DU PROJET).

Celle-ci porte sur la détection du câble avec le NPU de la carte, et sur son optimisation.

## Résumé

Sur le processeur de la carte, le modèle mettait 16 secondes par image. Il a fallu installer les
logiciels du NPU, convertir le modèle en int8 et le brancher sur la chaîne ROS. Avec le NPU, on est
descendu à 303 ms par image.

La chaîne est ensuite passée sous ROS 2 Jazzy. Deux changements ont permis d'aller plus loin :
envoyer l'image directement en int8, et reconvertir le modèle en mode par tenseur. On est
aujourd'hui à 174 ms par image.

## Les temps

| Étape | Temps par image | Images par seconde |
|---|---|---|
| Processeur de la carte (ONNX Runtime) | 16,4 s | 0,06 |
| NPU dans la chaîne ROS | 303 ms | 3,3 |
| Image envoyée en int8 | 265 ms | 3,8 |
| Modèle quantifié par tenseur | 174 ms | 5,7 |

## La chaîne de traitement

```mermaid
flowchart LR
    B["Sonar<br/>(rosbag, PC)"] --> W["sidescan_processing<br/>image waterfall"]
    W --> D["cable_detection_ai<br/>prépare l'image"]
    D <-->|socket| S["serveur NPU<br/>HarDNet int8"]
    D --> T["cable_tracker<br/>suit le câble"]
```
