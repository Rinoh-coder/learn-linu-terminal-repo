# NAVIGATION
## Afficher le répertoire de travail

La commande pwd signifie Print Working Directory (afficher le répertoire de travail). Elle affiche le chemin complet du répertoire dans lequel tu te trouves actuellement.

Lorsque tu ouvres un terminal, tu te trouves dans ton répertoire personnel. La commande pwd t’aide à confirmer exactement où tu te trouves dans le système de fichiers à tout moment.

Il suffit de taper pwd et d’appuyer sur Entrée :

    pwd

Le résultat ressemblera à ceci :

    /tmp/user/home

Sur ton propre ordinateur, le répertoire personnel est généralement quelque chose comme /home/yourname. Ce bac à sable le monte sous /tmp/user/home, donc c’est ce que pwd affiche ici.

Cela s’appelle un chemin. Il indique l’emplacement complet de ton répertoire actuel, à partir de la racine du système de fichiers (/).

Comprendre les chemins :

    / : la racine de l’ensemble du système de fichiers
    /home : le dossier qui contient les répertoires personnels des utilisateurs, comme /home/yourname

    /home/documents : un dossier documents à l’intérieur de /home

pwd est particulièrement utile lorsque vous avez parcouru plusieurs niveaux de dossiers et avez besoin de vous rappeler où vous vous trouvez.

## Lister les fichiers
La commande ls signifie lister. Elle vous montre tous les fichiers et dossiers dans votre répertoire actuel.Il suffit de saisir ls et d’appuyer sur Entrée :

    ls

La sortie affichera tout ce qui se trouve dans ton emplacement actuel :

    documents readme.txt

Options utiles que tu peux ajouter à ls :ls -l : affiche une liste détaillée avec les tailles des fichiers, les permissions et les dates :

    ls -l

ls -a : affiche tous les fichiers, y compris les fichiers cachés qui commencent par un . :

    ls -a

ls -la : combine les deux options et affiche une liste détaillée de tous les fichiers, y compris les fichiers cachés :

    ls -la

Vous pouvez également lister le contenu d’un dossier spécifique en transmettant son nom :

    ls documents

Cela affiche le contenu du dossier documents sans avoir à y accéder au préalable.

## Changer de répertoire

La commande cd signifie Change Directory. Elle te permet de naviguer d’un dossier à un autre dans le système de fichiers.

Pour accéder à un dossier, tape cd suivi du nom du dossier :

    cd documents

Après avoir exécuté cette commande, tu te trouves maintenant dans le dossier documents. Tu peux le confirmer avec pwd :

    /home/documents

Façons utiles d’utiliser cd :

cd ... Remonte d’un niveau vers le répertoire parent :

    cd ..

cd ~ : accède directement à ton répertoire personnel depuis n’importe où :

    cd ~

cd / : va à la racine du système de fichiers, tout en haut du système de fichiers :

    cd /

cd - : revenir au répertoire précédent dans lequel tu te trouvais :

    cd -

Conseil : Tu peux combiner cd avec ls et pwd pour explorer ton système de fichiers en toute confiance : lister ce qui s’y trouve, y accéder et vérifier où tu te trouves.

## Chemins absolus et relatifs

Lorsque tu navigues dans le système de fichiers, tu peux désigner un emplacement de deux façons : en utilisant un chemin absolu ou un chemin relatif.

Chemin absolu : il commence à la racine du système de fichiers (/). Il pointe toujours vers le même emplacement, où que tu te trouves :

    cd /home/documents

Un chemin absolu commence toujours par /.

Chemin relatif : commence à partir de votre répertoire actuel. Il dépend de l’endroit où vous vous trouvez en ce moment :

    cd documents

Si vous vous trouvez actuellement dans /home, cela vous conduira à /home/documents.

Comparaison des deux :

    Si tu es dans /home et que tu veux aller dans /home/documents :
    Chemin absolu : cd /home/documents
    Chemin relatif : cd documents

    Si tu te trouves dans /home/documents et que tu veux remonter d’un niveau :
    Chemin absolu : cd /home
    Chemin relatif : cd ..

Symboles spéciaux des chemins relatifs :

    . Désigne ton répertoire actuel

    .. Désigne le répertoire parent (un niveau au-dessus)

Voici coment ça ressemble

    cd ./documents   # équivaut à : cd documents
    cd ..            # remonter d’un niveau

## 
