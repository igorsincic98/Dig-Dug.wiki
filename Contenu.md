Bienvenue sur l'index du Game Design Document de Dig Dug (1982)

# Introduction
## [Concept](https://github.com/igorsincic98/Dig-Dug/wiki/Concept)
   * But de jeu
## Mécanique

### Déplacement

Le personnage de Dig Dug peut se déplacer horizontalement et verticalement sous terre dans la zone affiché, sauf si il rencontre un roché sur sa route. En se déplaçant celui-ci creuse des galeries automatiquement en avançant. À noter qu'il ne peut se déplacer qu'a l'ohrizontale à la surface. Une fois les tunnels creusés ils sont empruntable par le personnage et les ennemis.



### Ennemis

il y a 2 type ennemis patrouillant dans des tunnels présent dès le début du niveau. Ils ont 2 possibilité pour en sortir : <br><br>
1 - Si le joueur creuse et atteint le tunnel ou ce trouve l'ennemie. <br>
2 - Au bout d'un certain temps, l'ennemi peut passer en mode fantôme et traverser la terre pour atteindre d'autre tunnel. <br> <br>
Une fois libéré il va se diriger vers le joueur soit en mode fantôme, soit en utilisant les tunnels creusés par le joueur, dans se cas de figure, l'ennemi va patrouiller dans le tunnel puis prendre en chasse le joueur quand il le trouvera. <br><br> Les ennemis ont un spawn défini pour chaque niveau, Ils spawn avec des tunnels sous terre et font tous la meme taille. À noter qu'il peut il y avoir maximum 6 tunnel par niveau et qu'il peut y avcoir jusqu'à 2 ennemi par tunnel.<br>



<div align=center><img src="https://static.wikia.nocookie.net/digdug/images/a/af/Fygar_pac8.gif/revision/latest?cb=20230412025749"><img src="https://static.wikia.nocookie.net/digdug/images/3/3d/Fygar_Ac.gif/revision/latest?cb=20230412025437"></div>

<p align=center><b>Fygars</b><br>
Fygars peut cracher des flammes à certain moment qui peuvent toucher le joueur proche devant lui. Il peut également toucher le joueur directement pour l'éliminer. Ses flamme peuvent traverser les fines parois et être seulement utilisé en verticale.</p>



<div align=center><img src="https://static.wikia.nocookie.net/digdug/images/8/8d/Pooka_pac8.gif/revision/latest?cb=20230411042035"><img src="https://static.wikia.nocookie.net/digdug/images/6/64/Pooka_Ac.gif/revision/latest?cb=202304110418585"></div>

<p align=center><b>Pooka</b><br>
Pooka se déplace en suivant le joueur jusqu'à se qu'il le touche pour l'éliminer. Si il suis le joueur pendant un certain temps, il augmentera ça vitesse.
</p>



### Élimination des énnemis

Dig Dug à une petite pompe qui peut utiliser en lançant le tuyaut devant lui pour gonflet les énnemis proche, en gonflant l'ennemi implose et donne un score *voir tableau des score\**.

### Rocher

Les rochers sont des objets qui, comme pour les ennemis, ont un spawn défini pour chaque niveau et peuvent apparaitre entre 3 à 5 rocher par niveau. Ils ont la capacité de ne pas être creusé et traversé par le joueur et est considéré comme un obstacle. Néanmoins, les rochers peuvent être servit pour éliminer les ennemis, si une galerie est creuser sufisament proche en dessou d'un rocher, celui-ci va tomber dans la galerie sous lui et peut écraser les ennemis présent sur ça trajectoire. À l'élimination de ou des ennnemis, le joueur reçoit un score *voir tableau des score\**. À noter qu'il peut aussi écraser le joueur si il ne s'écarte pas assez vite de la trajectoire du rocher. <br><br>Si de fine parois entre 2 tunnel sont présent sur la trajectoire du rocher, il va passer au travers et détruire cette fine couche de terre.
<div><img src="https://static.wikia.nocookie.net/digdug/images/6/6e/BoulderCE.png/revision/latest?cb=20221211013857"><img src="https://static.wikia.nocookie.net/digdug/images/a/a4/NCV2-DD_Rock.gif/revision/latest?cb=20260906182531"></div>



### Vegetable Treats

Les Vegetable Treats apparaissent au centre du niveau après avoir fait tomber 2 rocher. il en existe plusieur et Vegetable Treats qui donne un certain score en plus après l'avoir ramasser par le joueur. 1 seul peut apparaitre par niveau.

<table class="fandom-table">
<caption>Vegetable Treats
</caption>
<tbody><tr>
<td>Carrrot
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/c/c3/Carrot.png/revision/latest?cb=20230418004051" class="mw-file-description image"><img alt="Carrot" src="https://static.wikia.nocookie.net/digdug/images/c/c3/Carrot.png/revision/latest?cb=20230418004051" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element lazyloaded" data-image-name="Carrot.png" data-image-key="Carrot.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/c/c3/Carrot.png/revision/latest?cb=20230418004051"></a></span>
</td>
<td>Worth 400 Points
</td></tr>
<tr>
<td>Turnip
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/b/b7/Turnip.png/revision/latest?cb=20230418004144" class="mw-file-description image"><img alt="Turnip" src="https://static.wikia.nocookie.net/digdug/images/b/b7/Turnip.png/revision/latest?cb=20230418004144" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element lazyloaded" data-image-name="Turnip.png" data-image-key="Turnip.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/b/b7/Turnip.png/revision/latest?cb=20230418004144"></a></span>
</td>
<td>Worth 600 Points
</td></tr>
<tr>
<td>Mushroom
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/8/8c/Mushroom.png/revision/latest?cb=20230418004227" class="mw-file-description image"><img alt="Mushroom" src="https://static.wikia.nocookie.net/digdug/images/8/8c/Mushroom.png/revision/latest?cb=20230418004227" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element lazyloaded" data-image-name="Mushroom.png" data-image-key="Mushroom.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/8/8c/Mushroom.png/revision/latest?cb=20230418004227"></a></span>
</td>
<td>Worth 800 Points
</td></tr>
<tr>
<td>Cucumber
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/7/71/Pickle.png/revision/latest?cb=20230418004358" class="mw-file-description image"><img alt="Pickle" src="https://static.wikia.nocookie.net/digdug/images/7/71/Pickle.png/revision/latest?cb=20230418004358" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element lazyloaded" data-image-name="Pickle.png" data-image-key="Pickle.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/7/71/Pickle.png/revision/latest?cb=20230418004358"></a></span>
</td>
<td>Worth 1,000 Points
</td></tr>
<tr>
<td>Eggplant
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/8/8f/Eggplant.png/revision/latest?cb=20230418004431" class="mw-file-description image"><img alt="Eggplant" src="https://static.wikia.nocookie.net/digdug/images/8/8f/Eggplant.png/revision/latest?cb=20230418004431" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element ls-is-cached lazyloaded" data-image-name="Eggplant.png" data-image-key="Eggplant.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/8/8f/Eggplant.png/revision/latest?cb=20230418004431"></a></span>
</td>
<td>Worth 2,000 Points
</td></tr>
<tr>
<td>Green Pepper
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/8/81/Bellpepper.png/revision/latest?cb=20230418011647" class="mw-file-description image"><img alt="Bellpepper" src="https://static.wikia.nocookie.net/digdug/images/8/81/Bellpepper.png/revision/latest?cb=20230418011647" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element ls-is-cached lazyloaded" data-image-name="Bellpepper.png" data-image-key="Bellpepper.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/8/81/Bellpepper.png/revision/latest?cb=20230418011647"></a></span>
</td>
<td>Worth 3,000 Points
</td></tr>
<tr>
<td>Tomato
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/9/9d/Tomato.png/revision/latest?cb=20230418011938" class="mw-file-description image"><img alt="Tomato" src="https://static.wikia.nocookie.net/digdug/images/9/9d/Tomato.png/revision/latest?cb=20230418011938" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element ls-is-cached lazyloaded" data-image-name="Tomato.png" data-image-key="Tomato.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/9/9d/Tomato.png/revision/latest?cb=20230418011938"></a></span>
</td>
<td>Worth 4,000 Points
</td></tr>
<tr>
<td>Garlic
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/c/cc/Garlic.png/revision/latest?cb=20230418012017" class="mw-file-description image"><img alt="Garlic" src="https://static.wikia.nocookie.net/digdug/images/c/cc/Garlic.png/revision/latest?cb=20230418012017" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element ls-is-cached lazyloaded" data-image-name="Garlic.png" data-image-key="Garlic.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/c/cc/Garlic.png/revision/latest?cb=20230418012017"></a></span>
</td>
<td>Worth 5,000 Points
</td></tr>
<tr>
<td>Water Melon
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/0/06/Watermelon.png/revision/latest?cb=20230418012219" class="mw-file-description image"><img alt="Watermelon" src="https://static.wikia.nocookie.net/digdug/images/0/06/Watermelon.png/revision/latest?cb=20230418012219" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element ls-is-cached lazyloaded" data-image-name="Watermelon.png" data-image-key="Watermelon.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/0/06/Watermelon.png/revision/latest?cb=20230418012219"></a></span>
</td>
<td>Worth 6,000 Points
</td></tr>
<tr>
<td>Galaxian
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/0/09/Galaxian.png/revision/latest?cb=20230418012326" class="mw-file-description image"><img alt="Galaxian" src="https://static.wikia.nocookie.net/digdug/images/0/09/Galaxian.png/revision/latest?cb=20230418012326" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element ls-is-cached lazyloaded" data-image-name="Galaxian.png" data-image-key="Galaxian.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/0/09/Galaxian.png/revision/latest?cb=20230418012326"></a></span>
</td>
<td>Worth 7,000 Points
</td></tr>
<tr>
<td>Pineapple
</td>
<td><span class="mw-default-size" typeof="mw:File"><a href="https://static.wikia.nocookie.net/digdug/images/f/fb/Pineapple.png/revision/latest?cb=20230418012602" class="mw-file-description image"><img alt="Pineapple" src="https://static.wikia.nocookie.net/digdug/images/f/fb/Pineapple.png/revision/latest?cb=20230418012602" decoding="async" loading="lazy" width="16" height="16" class="mw-file-element ls-is-cached lazyloaded" data-image-name="Pineapple.png" data-image-key="Pineapple.png" data-relevant="0" data-src="https://static.wikia.nocookie.net/digdug/images/f/fb/Pineapple.png/revision/latest?cb=20230418012602"></a></span>
</td>
<td>Worth 8,000 Points
</td></tr></tbody></table>

À noter que les Vegetable Treats disparraissent 10 seconde après avoir spawn si le joueur ne les rammasse pas.


## Fin de partie

<div align=center><img src="https://static.wikia.nocookie.net/digdug/images/8/8d/Pooka_pac8.gif/revision/latest?cb=20230411042035"><img src="https://static.wikia.nocookie.net/digdug/images/8/8d/Pooka_pac8.gif/revision/latest?cb=20230411042035"></div>
## Univers