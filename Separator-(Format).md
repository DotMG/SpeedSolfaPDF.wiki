# La ligne des séparateurs

Pour présenter le solfa, nous devons tout simplement grouper le même syllabe et les notes qui vont avec dans un seul bloc. Au niveau du pdf, la présentation c'est tout simplement de séparer les notes et les paroles en une série de blocs, et chaque bloc contient un ou quelques syllabes. Le bloc sera aligné au centre, chaque bloc aura la même taille (largeur et hauteur). Dans notre exemple de la chanson "Tia zaza", le premier bloc comprendra les notes et paroles suivants : 

    d :
    d :
    m :
    d :
    Ti-
    Tra-
    Vo-

Pour cela, nous devons définir quels caractères du template du solfa permettent de séparer les notes en blocs. Ainsi, si seul le caractère "deux-points" est défini comme séparateur, SpeedSolfaPDF se contentera de séparer le template par les caractères deux-points, et toute suite de caractères entre deux de ces signes sera constituée en un seul bloc.

La ligne séparateur commence par les trois caractères lettre S, chiffre zéro et caractère deux-points. Tout ce qui suit ces trois caractères sont des séparateurs.

De la même manière qu'une phrase peut être séparée par des ponctuations, le template sera donc séparé en bloc par les caractères de cette ligne S0:

Dans le cas d'exemple mentionné plus haut où seul le caractère deux-points constitue un séparateur, la ligne S0 sera ecrite comme suit :

    S0::

Voyons maintenant le principal type de ligne de ce format : le [template](https://github.com/DotMG/SpeedSolfaPDF/wiki/Template-(Format)).