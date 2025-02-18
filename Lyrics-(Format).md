# Les lignes de type Lyrics

Ce sont les lignes où l'on met les textes de chaque verset. Elles commencent par la lettre L suivie d'un chiffre et du caractère "deux-points". Chaque verset est à écrire sur une ligne.

Les paroles sont à découper en syllabes, où une syllabe correspond à un bloc tel que défini avec les lignes de type séparateur et template. C'est le caractère "Underscore" qui délimité les syllabes. Si le caractère "Underscore" doit être placé à côté d'un espace, il faut mettre l'espace avant et le caractère Underscore après. La raison c'est que si un caractère différent d'un espace précède le séparateur de texte "Undescore", le syllabe d'avant est suffixé d'un tiret dans le PDF.

    Ti_a _za_ za devient  Ti-   a       za-    za

Plusieurs Underscore successifs peuvent être remplacé par un seul underscore suivi d'un chiffre indiquant le nombre d'occurences.

Exemple : _3 est équivalent à trois Underscores. Celà est utile quand le même syllabe est utilisé pour plusieurs blocs de suite.

## SmartLyrics

Séparer chaque syllabe par le caractère "underscore" peut être fastidieux. Pour certaines parôles d'une chanson, surtout les chansons en malgache, chaque syllabe se termine généralement par une ou un groupe de voyelles. Si cette séparation automatique en syllabe peut être avantageux, on peut remplacer le caractère d'identification L du type de ligne Lyrics par la lettre Y indiquant que c'est un smartlYrics. Cette découpe intelligente fonctionne comme suit : chaque voyelle suivie d'une consonne termine une syllabe, ainsi que chaque espace.

Il est à noter que le caractère underscore peut être utilisé pour rajouter une séparation là où c'est nécessaire. Par exemple : le mot "TIA" et une consonne suivie de deux voyelles. En séparation "intelligente", ces trois lettres forment une seule syllabe car les deux voyelles I et A se suivent et forment un groupe. Or, dans la lecture de la chanson, ce mot doit être scindé en deux syllabes TI + A. Pour ce faire, il suffit de rajouter un underscore après la voyelle I.

Parfois, il faut annuler l'effet de cette découpe intelligente. Exemple : 
Y1:Ho anay izay kely
serait scindée automatiquement en 7 syllabes.
Ho+ a+ nay + i+ zay + ke+ ly.

Or on ne veut que 6 syllabes car [nay i] doivent être groupé. Pour ce faire, il suffit de rajouter un 0 après l'espace après nay.

Y1: Ho anay 0izay kely.

Si on voulait séparer les syllabes de la manière suivante :
Ho+ a+ nay+ izay+ ke+ ly.

Dans ce cas, il faut mettre le caractère 0 après i avant zay, comme suit :

Y1: Ho anay i0zay kely.