Bienvenue sur le Wiki de Ralf' Le Contrôleur!

Vous trouverez ici toutes les spécifications, explications et descriptions des différentes parties du projet _Ralf' Le Contrôleur_ .

# Description du projet
## Contexte
Ce projet s'inscrit dans le module optionnel Culture Maker, encadré par M. Jeremie Crenne. Il vise à initier et sensibiliser les élèves à la pratique du DIY (Do It Yourself) par la conception et la réalisation d'un contrôleur MIDI.

## Le contrôleur.
### Pourquoi un contrôleur ?
Il arrive souvent, lorsque l'on utilise des logiciels d'assistance à la création (Photoshop, Ableton, Blender etc.), que les périphériques de saisie « classiques » (souris, trackpad, clavier) ne suffisent plus. Il est donc intéressant pour un grand nombre de personnes d'avoir à disposition d'autres périphériques, que nous appellerons « contrôleurs », plus adaptés à leurs besoins.

### Quel type de contrôleur ?
Ce contrôleur, que nous avons décidé de nommer Ralf', doit respecter un certain nombre de contraintes : 

- Il doit être modulaire, afin que l'utilisateur puisse l'adapter à ses besoins ;
- Il doit offrir plusieurs types de boutons de réglages (potentiomètres rotatifs, boutons poussoir, sliders...), afin de contrôler de manière adaptée un grand nombre de fonctions logicielles ;
- Il doit être entièrement configurable de manière intuitive, à l'aide d'une interface graphique logicielle.

Nous avons choisi d'utiliser le standard MIDI, pour sa simplicité d'utilisation et le nombre de ressources disponibles sur internet. De plus, le MIDI est compatible avec le standard USB et il sera donc possible de brancher Ralf' par un simple câble USB.

En ce qui concerne l'électronique embarqué, nous avons basé notre projet sur une carte Teensy 3.2. Cette carte, construite autour d'un microcontrôleur %insert reference%, offre de nombreux avantages : son prix, sa documentation, ses nombreuses bibliothèque et sa compatibilité Arduino.