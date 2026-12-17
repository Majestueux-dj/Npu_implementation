# 7. Où passe le temps

Pour aller plus loin, il fallait savoir où le NPU passe son temps. Le pilote sait le mesurer,
opération par opération, quand on active son profil.

## La mesure

Il suffit d'ajouter ces variables d'environnement dans une copie du script de test :

```python
os.environ['VIV_VX_ENABLE_CACHE_GRAPH_BINARY'] = '0'
os.environ['VIV_VX_DEBUG_LEVEL'] = '1'
os.environ['VIV_VX_PROFILE'] = '1'
os.environ['CNN_PERF'] = '1'
os.environ['NN_EXT_SHOW_PERF'] = '1'
```

Le cache est désactivé pour que le pilote recompile le modèle et décrive chaque opération. Le
script s'appelle `infer_hardnet_npu_profil.py`. Attention à bien arrêter la chaîne avant, sinon le
profil reste bloqué. Dans le conteneur `jazzy` :

```bash
cd /project
python3 infer_hardnet_npu_profil.py images_waterfall/waterfall_0000.png > profil_npu.log 2>&1
```

Le journal fait plusieurs mégaoctets. Pour s'y retrouver, `analyse_profil_npu.py` regroupe les
opérations par type et additionne leurs temps, sur le PC :

```bash
scp root@<IP_CARTE>:/root/project/profil_npu.log ~/workspace/optimisation/
python3 ~/workspace/optimisation/analyse_profil_npu.py ~/workspace/optimisation/profil_npu.log
```

## Les temps par type d'opération

| Opération | Temps | Part |
|---|---|---|
| Convolutions | 142 ms | 36 % |
| « BatchNorm » | 108 ms | 27 % |
| Copies de données | 88 ms | 22 % |
| Réorganisation des données | 32 ms | 8 % |
| Autres (redimensionnement, conversions…) | 23 ms | 6 % |

Le total fait 393 ms, alors qu'une image prend 253 ms sans profil. Le profil ralentit le NPU, il
vaut donc mieux regarder les parts que les durées.

## Les opérations « BatchNorm »

Le modèle converti ne contient aucune couche BatchNorm, mais le NPU exécute 70 opérations
`vxcBatchNorm_F16_F16_F16_toU8`, soit 27 % du temps. Le modèle a aussi 70 convolutions quantifiées
par canal.

## La mémoire du NPU

La mémoire interne du NPU fait 254 Ko. L'image d'entrée fait 1,6 Mo, et la sortie d'une seule
couche du début du modèle fait 12,6 Mo. Le NPU ne peut donc pas tout garder : il lit un
morceau dans la DDR, le calcule, et réécrit le résultat dans la DDR.

```mermaid
flowchart LR
    D["DDR de la carte<br/>plusieurs Go, lente"] <-->|"allers-retours<br/>à chaque couche"| N["NPU<br/>mémoire interne 254 Ko, rapide"]
```

Le profil donne le trafic avec la DDR :

| Par image | Volume |
|---|---|
| Lu dans la DDR | 582 Mo |
| Écrit dans la DDR | 321 Mo |
| Total | 903 Mo |
