## Architecture

![image architecture globale](https://github.com/leovetter/images/blob/master/archi.png)

## StartActivity

La _StartActivity_ est l'activité principale de l'application.

Voici ses rôles :

* Appelle à sa création le service PureData,
* Initialise les composants visuels,
* Gère l'interaction avec l'utilisateur (clics).

## LocationProvider

Le _locationProvider_ récupère fréquemment :

* la position de l'utilsateur via le GPS,
* l'orientation de l'utilisateur par rapport au nord, en utilisant l'accéléromètre et le champ magnétique.

## TreeFinder

Le TreeFinder, prend en entrée les données et espèces des arbres environnants. A partir de celle-ci, il calcule les pistes musicales à jouer, leur intensité et leur position spatiale.

### Fonctionnement détaillé

Le TreeFinder est appellé assez régulièrement (environ toutes les 750 msec.) dans un Thread à priorité faible.

Dans un premier temps, il récupère les arbres dans un rayon relativement large.

Pour chaque arbre, il va associer un score en fonction de la distance (`getScore()`) : plus la distance est grande, plus le score est faible (fonction inverse). Les arbres seront ensuite groupés par espèce, pour faire un score d'espèce. Pour chaque espèce, un multiplicateur est appliqué, les arbres rares produisant plus de bruit (`getSpeciesVolumeScoreMultiplier()`).

Ensuite les scores des espèces sont additionnés par piste musicale, puis les volumes calculés (fonction arctan).

A chaque étape, la nouvelle position du son est calculée (`getNewCenterPosition()`).

L'état désiré est enfin renvoyé.


## SoundPlayer

Le _SoundPlayer_ prend en entrée l'état musical désiré (donné par le TreeFinder), et le transforme en prenant en compte la position fine et orientation de l'utilisateur.

### Fonctionnement détaillé

Le _soundPlayer_ est appellé très régulièrement (environ toutes les 25 msec.) dans un Thread à priorité élevée.

Il prend en entrée des pistes, intensités et positions, et en sortie des pistes et un volume oreille droite / oreille gauche.

Il faut dans un premier temps calculer l'angle formé entre la source sonore, l'utilisateur et son orientation (direction du téléphone).

Pour ce faire, l'angle θ₁ avec le nord est récupéré depuis le _LocationProvider_, et ajouté à θ₂, l'angle calculé location du son/utilisateur/Nord.
<img src="http://i1113.photobucket.com/albums/k507/Nicolas_Reynolds/Screenshot%20from%202015-01-29%20214006_zpskjr6qstb.png" border="0" alt=" photo Screenshot from 2015-01-29 214006_zpskjr6qstb.png" height="400"/>

Enfin, le ratio gauche / droite est calculé à partir de l'angle.

## Fichier PureData

Le fichier PureData prend en entrée l'état sonore désiré et l'applique à la sortie des écouteurs.

## Initialisation BDD

Lors du premier lancement de l'application, une base de données locale est générée.

Celle-ci contient les _Tree_ et _Species_ :

* _Tree_ contient arbres : leurs informations (position, espèce, hauteur, etc.).
* _Species_ contient les espèces, : leur nom, numéro de piste à jouer et nombre total d'arbres.

Cette base est générée à partir de deux fichiers JSON stockés localement.

## Stockage des fichiers sonores

[à venir]

