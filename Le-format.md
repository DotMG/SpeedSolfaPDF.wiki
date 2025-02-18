## Le format du fichier source

SpeedSolfaPDF est un outil dont le but est de pouvoir générer le plus rapidement possible un fichier pdf contenant des notes de musique au format Sol-Fa. Utiliser un éditeur de texte comme Microsoft Word ou Libreoffice Writer ou PDF Creator est peut-être pénalisant. SpeedSolfaPDF se propose de transformer un fichier texte en fichier PDF, suivant un format qui est inventé pour l'occasion. Pour avoir une idée du format, nous allons voir comment saisir les notes de la chanson "Tia Zaza", numéro 813 de la Cantique "Fihirana FFPM".

Les notes sont comme suit :

    d : d | d : m || r : r | r : f || m : m | r : r | d : - | - : ||
    d : d | d : d || t,: t,| t,: r || d : d | t,: t,| d : - | - : ||
    m : m | m : s || s : s | s : s || s : s | f : f | m : - | - : ||
    d : d | d : d || s,: s,| s,: t,|| d : d | s,: s,| d : - | - : ||

En supposant qu'on veuille tout simplement générer un SolFa avec une police de caractères à largeur fixe, nous aurons quand même besoin de taper beaucoup de ponctuations et d'espacements.

Pour SpeedSolfaPDF, la saisie de cette partie de musique est réalisée en deux étapes : la première étape consiste à saisir un modèle (template) et la seconde à saisir les notes sans tenir compte du formatage.

Le template pour ces notes sera : 

`{D:D!D:M/R:R!R:F/M:M!R:R|D:-!-:/}`

Dans ce template, chacune des lettre DRMFSLT sera remplacé par une autre note.
Les ponctuations qui sont deux-points, point d'exclamation, barre verticale et le tiret seront répétées pour chaque note.
Le point d'exclamation sera remplacé par une barre verticale, le slash par une double barre

Avec ce template, la saisie des notes Soprano, Alto, Tenor, Bass se fera sans tenir compte des espacements.
Pour la première ligne (Soprano), il suffira de saisir : dddmrrrfmmrrd
Pour la deuxième ligne (Alto), il suffira de saisir : ddddt,t,t,rdddt,d

Le template est identifié par une ligne qui commence par T0 suivi du caractère deux-points.
Les notes seront identifiées par des lignes qui commencent par la lettre N, suivi d'un chiffre (1 pour la première voix, 2 pour la deuxième voix, etc...) et d'un deux-points.

Ainsi, notre fichier txt sera :

    T0:{D:D!D:M/R:R!R:F/M:M!R:R|D:-!-:/}
    N1:dddm|rrrf|mmrrd
    N2:ddddt,t,t,rddt,t,d
    N3:mmmsssssssffm
    N4:dddds,s,s,t,dds,s,d

Il existe 6 types de ligne (actuellement) pour ce format.

* M0: Metadata / ligne contenant les métadonnées (Titre de la chanson, auteur, compositeur, tonalité, mesure, ...)
* S0: Separator / Indique quels caractère du template permettent de grouper les notes.
* T0: Template / Le modèle des notes
* Nx: Notes (x varie de 1 à n)
* Lx: Lyrics / Les parôles de la chanson (x varie de 0 à n)
* Yx: SmartLyrics / Les parôles de la chanson (x varie de 0 à n). Même utilité que Lx mais avec une interprétation un peu plus intelligente.

Maintenant, voyons en détail chacun de ces types de lignes. Commençons par les [Metadata](https://github.com/DotMG/SpeedSolfaPDF/wiki/Metadata-(Format)).