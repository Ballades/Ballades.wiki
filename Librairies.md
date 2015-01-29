Librairies utilisées pour le projet

### LibPD
libpd permet d'utiliser PureData sur android. Pure Data est un logiciel de programmation graphique pour la création musicale et multimédia en temps réel.

[Article Wikipédia](http://fr.wikipedia.org/wiki/Pure_Data)

[Site de la communauté](http://puredata.info/)

[Répository GitHub](https://github.com/libpd/libpd)

De cette librairie, nous n'utilisons pour le moment (v1.2) pas les possibilités de génération de musique, mais uniquement la lecture simultanée de plusieurs pistes.

### greenDAO
greenDAO est un ORM exploitant des bases de données SQLite. Il permet de mapper nos objets Java en base de données.

[Site](http://greendao-orm.com/)

### Volley
Volley permet d'executer des requêtes HTTP. Il permet d’interroger l'API qui centralise les informations sur les arbres.

[Site](http://developer.android.com/training/volley/index.html)

Dans la version actuelle (v1.2) de l'application l'API centrale n'est pas utilisée, car toutes les données nécessaires sont chargées en local à partir de fichiers JSON.