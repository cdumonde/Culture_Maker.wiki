# Hardware : mise à jour des modules

Pour faire le lien entre les changements de position des modules (au grès de l'utilisateur) et la Teensy, cette partie met à jour une matrice dont le principe sera décrit ci-après.

## Les variables globales

Pour clarifier le code, des variables globales ont été définies. En particulier, les pins ont été nommées. De plus, les tableaux de sortie à transmettre aux autres équipes ont été déclarés.
* Un tableau (1x12) contenant les identifiants de chaque composant. (id)
* Un tableau (2x12) indiquant les valeurs renvoyées par les composants. (value)
* Un talbeau (2x12) fixant les branchements physiques à la Teensy. (pin)

Le principe est le suivant. Il est possible de connecter douze modules au maximum sur le contrôleur, d'où les dimensions des tableaux. 

## La fonction module_update()

Un premier balayage de la matrice (3x4) du contrôleur modulaire, couplé d'un masquage permet de remplir le tableau d'identifiants. La deuxième étape est d'affecter la valeur récupérée au tableau de valeurs, en fonction de l'identifiant et de la place du bloc.

## La fonction d'initialisation et le programme principal

L'initialisation permet d
