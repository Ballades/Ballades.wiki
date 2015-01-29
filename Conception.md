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

Le TreeFinder est appellé régulièrement (~3 sec.) dans un Thread à priorité faible.

[]

## SoundPlayer

Le _SoundPlayer_ prend en entrée l'état musical désiré (donné par le TreeFinder), et le transfère en information pour les entrées audio (pistes et volume de la sortie droite et gauche).

### Fonctionnement détaillé

## SamplePlayer

Le fichier _sample_player_

## Initialisation BDD

[à remplir]


