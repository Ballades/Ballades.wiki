Bienvenue sur le wiki de Ballades ! Vous y trouverez plus d'informations sur les choix techniques, la conception et les exigences minimales requises pour faire fonctionner l'application sur votre smartphone.

# Decription

Vivez une expérience musicale unique : le chant secret des arbres du Parc !

Ballades est une application d’expériences sonores. Muni de vos écouteurs dans le parc de la tête d’Or, vous entendrez pour chaque arbre autour de vous un son. L’ensemble de la forêt créera pour vous une ambiance relaxante, un paysage sonore unique.

Branchez vos écouteurs et laissez-vous guider par le son !

L’ambiance que vous entendrez dépendra directement de votre position, au bord d’une forêt de pin ou au milieu des Hêtres. Sentez votre environnement évoluer au fur et à mesure de vos déplacements.

-- Ne fonctionne qu'au Parc de la tête d'Or, à Lyon --


# Comportement général

# Conception

### Architecture globale

![image architecture globale](https://github.com/leovetter/images/blob/master/archi.png)

# Choix techniques
Ballades met à profit les capacités de plusieurs librairies. 

### greenDAO
greenDAO est un ORM exploitant des bases de données SQLite. Il permet de mapper nos objets Java en base de données.

http://greendao-orm.com/

### Volley
Volley permet d'executer des requêtes HTTP. Il permet d’interroger l'API qui centralise les informations sur les arbres.

http://developer.android.com/training/volley/index.html

### LibPD
libpd permet d'utiliser PureData sur android.

https://github.com/libpd/libpd

http://puredata.info/

