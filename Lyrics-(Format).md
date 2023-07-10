# Les lignes de type Lyrics

Ce sont les lignes où l'on met les textes de chaque verset. Elles commencent par la lettre L suivie d'un chiffre et du caractère "deux-points". Chaque verset est à écrire sur une ligne.

Les paroles sont à découper en syllabes, où une syllabe correspond à un bloc tel que défini avec les lignes de type séparateur et template. C'est le caractère "Underscore" qui délimité les syllabes. Si le caractère "Underscore" doit être placé à côté d'un espace, il faut mettre l'espace avant et le caractère Underscore après. La raison c'est que si un caractère différent d'un espace précède le séparateur de texte "Undescore", le syllabe d'avant est suffixé d'un tiret dans le PDF.

    Ti_a _za_ za devient  Ti-   a       za-    za

Plusieurs Underscore successifs peuvent être remplacé par un seul underscore suivi d'un chiffre indiquant le nombre d'occurences.

Exemple : _3 est équivalent à trois Underscores. Celà est utile quand le même syllabe est utilisé pour plusieurs blocs de suite.
