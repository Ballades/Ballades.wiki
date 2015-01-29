Bienvenue sur le wiki de ForestWaves ! Vous y trouverez plus d'informations sur la conception et les choix techniques propre à l'application

# Conception

### Architecture globale

![image architecture globale](https://github.com/leovetter/images/blob/master/archi.png)

#### LocationProvider

Ce service fournit au reste de l'application des informations concernant la position de l'utilisateur 

#### TreeFinder

Ce service permet à l'application d'interagir avec le modèle et les données en base.

# Choix techniques

ForestWaves met à profit les capacités de plusieurs librairies. 

### greenDao

greenDao est un ORM exploitant des bases de données SQLite. Il permet de mapper nos objets Java en base de données. 