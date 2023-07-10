# La ligne des métadonnées

Le fichier source aura besoin d'une ligne des métadonnées.
Les métadonnées disponibles et utiles sont : l'auteur, la tonalité de la chanson, le compositeur, la mesure, une instruction sur la rapidité, le titre de la chanson. On vient aussi d'ajouter la taille de la police des caractères pour les notes et les paroles.

Toutes ces métadonnées seront écrites dans une seule ligne du fichier source. Cette ligne sera identifié par la lettre M suivie du chiffe zéro et du caractères deux points. Chacune des informations ci-dessus sera séparée par la barre vérticale, et dans chaque partie, une lettre codifie le type de données, suivie du caractère deux-points et de la valeur de la donnée.

Les codes des métadonnées sont : 

* a: auteur (qui a écrit les paroles)
* c: tonalité (A, Ab, B, Bb, ...)
* h: compositeur (qui a créé la musique)
* l: taille de la police des caractères représentant les paroles, facultatif
* m: mesure, exemple : 4/4
* n: taille de la police des caractères représentant les notes, facultatif
* r: rapidité du rythme
* t: titre de la chanson

Un exemple d'une ligne des métadonnées sera : 

`M0:a:O. Eilersten|h:C.M. Bellman|t:Tia zaza, tia zaza|c:G|m:4/4|r:P.M.`

Regardons maintenant le format de la ligne indiquant les [séparateurs](https://github.com/DotMG/SpeedSolfaPDF/wiki/Separator-(Format)).
