# INTRODUCTION
## Terminal
Le terminal est une interface textuelle puissante qui te permet de communiquer directement avec le système d’exploitation de ton ordinateur.  

Au lieu de cliquer sur des boutons et des icônes, tu saisis des commandes pour parcourir les fichiers, lancer des programmes et gérer ton système. Apprendre à utiliser le terminal est une compétence essentielle pour tout développeur.  

## Commandes
La commande echo est l’une des commandes de terminal les plus simples et les plus utiles. Elle affiche du texte à l’écran :

echo "Hello World!"

Lorsque tu appuies sur Entrée, le shell lit ta commande, l’exécute et affiche le résultat :

Hello World!

Une commande de terminal suit généralement cette structure :

command "argument"

    command : le programme que tu veux exécuter (par exemple, echo)
    argument : l’entrée que tu transmets à la commande (par exemple, "Hello World!")

Remarque : Le terminal est sensible à la casse. Par exemple :

echo "Hello World!"
Echo "Hello World!"

La première ligne affiche Hello World!, mais la seconde échoue avec une erreur not found : la commande s’appelle echo, et Echo est un nom différent.

## Commentaires
Les commentaires sont des lignes de votre script shell que le shell ignore. Ils servent à ajouter des notes et des explications à votre code pour qu’il soit compréhensible par les humains.

Dans le shell, un commentaire commence par un # au début d’une ligne ou après un espace. Tout ce qui se trouve entre ce # et la fin de la ligne est ignoré :
    
    # Ceci est un commentaire  
    echo "Hello!"  # Ceci affiche aussi Hello!

Lorsque tu exécutes le code ci-dessus, seul Hello! est affiché : les commentaires sont complètement invisibles pour le shell.

Un # entre guillemets ou au milieu d’un mot ne démarre pas un commentaire : echo "Issue #5" affiche Issue #5.

Utilisations courantes des commentaires :

1. Expliquer ce que fait une commande :

        # Affiche un message de bienvenue  
        echo "Welcome to the terminal!"

2. Désactiver temporairement une commande :

        # echo "This line is disabled"  
        echo "This line will execute"

3. La ligne Shebang :

Un commentaire spécial tout en haut d’un script shell indique au système quel shell utiliser :

    #!/bin/bash
    echo "This script runs with Bash"

Cette ligne commence par #! (appelé un shebang), suivi du chemin vers le shell. C'est toujours la première ligne d'un script.

4. Commentaires TODO : marquer les tâches à venir :
        # TODO: Ajouter la gestion des erreurs ici
        echo "Processing files..."