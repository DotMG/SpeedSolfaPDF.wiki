# Installation

SpeedSolfaPDF utilise le moteur de rendu [tFPDF](http://www.fpdf.org/en/script/script92.php). Pour l'utiliser, il faut installer tFPDF.
Une fois tFPDF installé, les étapes à faire sont : 

* écraser le fichier tfpdf.php par celui de ce repository
* copier les fichiers de police de caractères dans le dossier font/unifont. Il s'agit de YanoneKaffeesatz-Light.ttf et FiraDot-Regular.ttf
* copier le dossier solfa dans le même niveau que le fichier tfpdf.php

Pour tester l'installation, aller sur le dossier solfa et lancer la commande
`php -f solfa.php samples/solfa-60.txt`
Cela devrait générer un fichier solfa-60.pdf