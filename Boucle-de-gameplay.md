
# Boucle de gameplay

Chaque partie se lance de manière identique, les niveaux étant tous prédéfinis, ce sont les choix du joueur, du labyrinthe qu'il creuse, qui modifient la partie en sa faveur, ou défaveur. 

## Début de partie

Le joueur commence au centre de la zone de jeu. Il peut ensuite se déplacer où il veut sur la zone, sauf s'il est bloqué par un rocher. Les ennemis apparaissent toujours au même endroit, en fonction du niveau. Initialement, les ennemis sont bloqués dans leur tunnel mais peuvent s'en échapper.

## Gameplay

Les ennemis peuvent s'échapper de leur tunnel soit lorsque le joueur creuse dans ces tunnels, soit en se faufilant dans la terre. Lorsqu'ils se faufilent, le terrain n'ai pas creusé, les ennemis changent d'aspect et se comportent comme des fantôme à travers le niveau jusqu'à qu'ils atteignent une zone creuse, ils reprennent alors leur aspect et comportement initial.

## Condition de fin de partie

Une partie se termine si le joueur meurt en ayant <b>perdu toutes ses vies</b>, le joueur peut alors rentrer son score dans la mémoire de l'arcade rattaché à un pseudo à trois lettres. Il est possible de continuer la partie pendant une longue durée sans mourir, cependant une fois le <b>niveau 256</b> atteint, pour des raisons de <b>limite de mémoire du support</b>, un ennemi apparaîtra sur Dig Dug directement en début de partie, le forçant à mourir en boucle jusqu'au <b>Game Over</b>.