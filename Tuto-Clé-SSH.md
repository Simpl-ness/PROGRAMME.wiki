# Tutoriel création clé SSH GitHub
## Etape 1 : Générer une nouvelle clé SSH

* Ouvrir votre terminal (ctrl + alt + T )

* Copier le texte suivant dans votre terminal en remplaçant l’adresse e-mail d’exemple par celle de votre compte GitHub :

          ssh-keygen -t rsa -b 4096 -C "your_email@exemple" 

* Valider

* Un message comme quoi une clé a été généré va apparaître ( Generating public/private rsa key pair.)

* Ensuite le message suivant va apparaître : 
  
      "Enter a file in which to save the key (/home/you/.ssh/id_rsa): [Press enter]"

* Appuyez sur la touche [Entrée], le message vous dit dans quel dossier votre " id_rsa " (cle ssh) va s'inscrire.

* Une fois fait, deux autres messages vont apparaître :

         "Enter passphrase (empty for no passphrase): [Type a passphrase]"
         "Enter same passphrase again: [Type passphrase again]"
* Ici, écrivez un mot de passe dont vous vous souviendrez pour les manipulations ultérieures. On va vous demandez de le faire deux fois pour le confirmer. Faites le deux fois en appuyant sur la touche [Entrée] pour valider à chaque saisie.

## Etape 2 : Ajouter votre clé SSH au " SSH-Agent "
* Pour commencer ouvrez votre terminal
* On va démarrer le "SSH-agent" en fond, pour cela entrez la commande suivante :

        eval "$(ssh-agent -s)"  

* Validez par la suite en appuyant sur la touche [Entrée]
* Un agent pid va être généré avec un code propre à vous, ne vous en préoccupez pas.
* Ensuite on va ajouter votre Clé privée SSH au ssh-agent. Entrez la commande suivante :

        ssh-add ~/.ssh/id_rsa

* On va passer à la prochaine étape qui consiste à ajouter votre clé  SSH sur votre compte GitHub.

## Etape 3 : Ajouter la clé SSH à votre compte GitHub
* Il va falloir copier la clé SSH. Pour faire simple et vous éviter des manipulations on va s"aider d"un petit programme.

* Ouvrez votre terminal
* Faire **sudo apt-get install xclip**
* Une fois installé, tapez la commande suivante, cela copiera automatiquement pour vous la clé ssh :

           xclip -sel clip < ~/.ssh/id_rsa.pub
* Maintenant allez sur votre navigateur internet et ouvrez votre Github.
* Connectez-vous si cela n'est pas fait.
* En haut à droite, cliquez sur votre photo(profil) et cliquez sur l"onglet *"Settings"*.
* Ensuite cliquez sur l"onglet **"SSH and GPG keys"**.
* Cliquez sur **"New SSH key"**.
* Donnez un titre à votre clé ssh (exemple : Personnal KEY)
* Dans la boite de dialogue en dessous du titre, faire clic droit avec votre souris et "coller" votre clé. 
* Maintenant, cliquez sur le bouton **"Add SSH key"**
* Github va vous demander confirmation en entrant votre mot de passe de votre compte Git, entrez-le et validez.
## Etape 4 : Création du fichier "Config"
* On va créer le fichier **"Config"** qui fera le lien entre votre machine locale et le serveur Github.
* Pour cela rendez-vous dans **"Fichiers"** puis dans votre **"Dossier personnel"**. Là, il faut chercher le dossier **".ssh"**. Bizarre, me direz-vous, il n'apparaît pas !!! Pas de panique cliquez sur **"Affichage"** et cliquez sur **"Afficher les fichiers cachés"**(ctrl + h en raccourci) et Wouaahhh on voit un dossier **.ssh** et divers dossiers.
* Ouvrez ce dossier **.ssh**, vous devriez avoir 3 documents (logiquement!), un **id_rsa**, un **id_rsa.pub** et un **known_hosts**.

* Dans ce même dossier créer un nouveau document appelé **"Config"**.

* Ouvrez-le avec un éditeur de texte et collez le code suivant :

        #Default Github
        Host github.com
        HostName github.com
        User git
        IdentityFile ~/.ssh/id_rsa
* Enregistrez et fermez le fichier. C"était pas sorcier,non !? Allez, c"est presque fini ! Courage !
## Etape 5 : Test de connexion !
* Maintenant que tous cela est paramétré, on va tester que tout fonctionne bien ! Après "toutes" ces manipulations ça serait bête !

* Rendez-vous sur votre compte Github, créez un nouveau répertoire, "test" par exemple.
* La vous devriez avoir une page qui s"ouvre avec les commandes "git" habituelles à exécuter avec le README.md etc...
* Ici grosse nouveauté, dans l"encadré bleuté où il est écrit **"Quick setup – if you"ve done this kind of thing before"**
* Juste en dessous vous avez **"or HHTPS | SSH "** , vous l"aurez compris (je pense) au lieu de rester en **HTTPS** on va cliquer sur **SSH** et là votre code en dessous a été modifié partiellement.
* Faite les étapes comme pour chaque création de dossier. Créer un dossier "test" sur votre pc.
* Une fois dans le dossier "test" faites clic droit "Ouvrir dans un terminal"
* Rentrez toutes les commandes "(git init git add etc... que github vous fournit)
* Arrivé à l"avant dernière ligne vous aurez certainement remarqué que au lieu d"avoir :

         git remote add origin https://github.com/votre_username/test.git
         On a :
         git remote add origin git@github.com:votre_username/test.git

* Rentrez la commande que github vous fournit et validez avec **git push -u origin master**.
* Suite à cela, une fenêtre va s"ouvrir et va vous demander un mot de passe de clé SSH ! WHAT IS IT!!!! Oui rappelez-vous dans l"ETAPE 1 le fameux mot de passe dont je vous ai dit de bien vous souvenir,que seul vous connaissez car c"est vous qui l"avez entré, ben c"est lui !!! Entrez le,cochez la petite case cela vous évitera cette manipulation à chaque push et cliquez sur valider.
* Dans la foulée la magie opère, GIT va push sur votre dossier test GitHub **sans vous demander vos identifant !!!** :smiley:  Enjoy !

## Etape 6 : Modification des dossiers .git existant 
* Bon, ça y est, vous pouvez push en SSH sans saisir vos identifiants ! Mais vous avez du le remarquer, seulement sur les nouveaux répertoires que vous créer sur GitHub avec l"option SSH.
* Mais comment faire appliquer le même principe sur des dossiers déjà existants. **HHMMMM GRANDE REFLEXION**, bon, j"arrête de vous embêter.

* Sur votre ordinateur rendez vous dans chaque dossier ou vous avez effectué un push en protocole HTTPS donc non SSH. (En clair les anciens dossiers avant toutes ces manipulations).
* Faites un clic droit dans chaque dossier et faite ouvrir dans un terminal.
* Entrez la commande suivante :

      git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
 
* Remplacez USERNAME par celui de votre compte GitHub et remplacez REPOSITORY par le nom du répertoire où vous êtes.
* Exemple : Vous êtes dans le dossier php-Exo5 (celui sur Github et identique ! Logiquement!!! sinon, voilà les problèmes !!!) et votre Username est zebulon.
* La commande sera : 

      git remote set-url origin git@github.com:zebulon/php-Exo5.git
* Répétez la manipulation sur tous vos dossiers et amusez-vous à PUSH :sweat_smile: 

Bon PUSH :smiley: 

**Tutoriel By Romain Guillot Promo 2 Coda Alès**