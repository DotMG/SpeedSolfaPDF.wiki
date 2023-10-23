# Le format du template

La ligne de template commence par la lettre T suivie du chiffre zéro et du caractère "deux-points". Le template est formé de quatre types de contenu : la note, le blanc, les ponctuations, et les marqueurs.

## La note

Dans une partition musicale, généralement, au même moment et pour la même durée, une à quatre notes sont jouées simultanément par quatre voix. La musique suit le même rythme pour chacune de ces quatre voix, mais chaque note peut être différente. Même s'il y a presque toujours une partie de la musique où une voix joue sa note plus longtemps qu'une autre, ou qu'une voix ne joue pas du tout (silence), on observe dans la plupart des cas le même rythme. Pour cette raison, dans ce format de fichier SolFa, on peut utiliser un template. Dans notre template, si une note est jouée par au moins l'une des voix disponibles, cette note sera représentée par l'un des caractères DRMFSLT. Ce caractère sera remplacé par une autre note ou par un blanc pour chacune des voix.

Au niveau de la ligne template, l'utilisation de l'un des sept caractères DRMFSLT n'a aucune signification particulière. On peut mettre partout la lettre D là où il y a une note à afficher mais cela ne changera rien au résultat.

## Le blanc

Pour un SolFa, le silence est représenté par un tiret. Au niveau de notre template, si pour un bloc donné, toutes les voix disponibles seront au silence, on pourra mettre un tiret dans la ligne template. Et cela évitera de saisir le tiret quand on fera la saisie des lignes notes. Autrement dit, un tiret au niveau du template sera tout simplement remplacé par un tiret partout au niveau des notes quand le template sera converti en solfa. Par contre, si au moins une des voix joue une note particulière pour un moment donné, il faut spécifier l'un des 7 caractères DRMFSLT au niveau du template. Pour les voix qui observeront un silence pendant cette note, la note de substitution du template sera tout simplement un tiret.

## La ponctuation

Les ponctuations subdivisent le temps dans un solfa. Les signes de ponctuation sont : double barre, barre verticale longue, barre verticale courte ou point d'exclamation, deux points, point, virgule. Dans le format du fichier source de SpeedSolfaPDF, toutes les ponctuations sont à écrire dans la ligne template, même si cette ponctuation ne concerne qu'une voix particulière. Les lignes de type note ne contiennent que les notes.

Parfois, les notes ne sont pas jouées en même temps pour toutes les voix. Le cas le plus fréquent c'est les demi-notes, c'est-à-dire un temps subdivisé en deux parties, mais le soprano joue la seconde partie, tandis que les autres voix jouent leur note depuis la première partie.
En Solfa, la représentation est la suivante : 

    |  -.d   :  (S)
    |   m    :  (A)
    |   s    :  (T)
    |   d    :  (B)

En fait, les notes m, s et d des voix Alto, Tenor et Bass sont équivalentes à la représentation suivante :

    |  -.d   :  (S)
    |  m.-   :  (A)
    |  s.-   :  (T)
    |  d.-   :  (B)

Cette seconde représentation montre que le temps est subdivisé en deux, et que, si la voix Soprano n'attaque sa note que lors de la deuxième moitié de la subdivision du temps, les autres voix attaquent la note depuis la première partie.

Ainsi, dans la ligne template, il faut prévoir deux demi-notes séparées par un point, autrement dit :

    |  M.D   :

Et pour les notes on fera (Pour comprendre les parenthèses, voir la paragraphe "Le souligné" ci-dessous) :

    -d
    (m-)
    (s-)
    (d-)

Les ponctuations "deux-points", "point", "virgule", "barre verticale longue" sont à écrire telles quelles dans le template. Les double-barres seront représentées par un "slash", et la barre verticale courte par le caractère "point d'exclamation". Par ailleurs, une phrase musicale pourra être placée entre accolades.

## Les marqueurs

Alors, comment représenter un point d'orgue? Ou les instructions comme D.S., $1, ...? On utilisera des marqueurs pour ces cas. La liste des marqueurs sont les suivantes :

    $Q - point d'orgue
    $< - début du signe <
    $> - début du signe >
    $= - fin du signe > ou <
    ${D.C.} - les marqueurs libres comme Da Capo.

Pour rajouter des instructions arbitraires, il faut mettre ces instructions dans le template entre accolades, et précéder l'accolade ouvrante avec le signe DOLLAR. A titre d'exemple, pour rajouter le signe $ dans le solfa, il faut écrire `${$}` dans le template.

## Le souligné

Si le même syllabe est à jouer sur plusieurs notes de suite, le SolFa représente cela en soulignant les notes (et/ou blancs) consécutifs. Pour le format de SpeedSolfaPDF, les notes qui seront soulignées seront à mettre entre parenthèses. Les parenthèses peuvent être placées sur la ligne Template, et dans ce cas, le soulignement concerne toutes les voix; ou alors on peut le mettre individuellement dans les lignes de type Notes concernées.

### Le souligné en pointillés

Dans certaines chansons, un souligné peut concerner une partie des versets uniquement. Le solfa ou le solfège présente cela par un ligne en pointillés. Pour générer cela avec SpeedSolfaPDF, il suffit de remplacer les parenthèses `()` par des crochets `[]`.

Voyons maintenant ce qu'il en est de la représentation des [notes](https://github.com/DotMG/SpeedSolfaPDF/wiki/Note-(Format)).

