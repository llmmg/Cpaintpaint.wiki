Welcome to the Cpaintpaint wiki!

# Cahier des charges
_Projet compilation - cpaintpaint_
Ruedin Cyril, Magnin Lancelot
## Contexte
Projet du cours compilateur de 3eme année à la he-arc
## Objectif
Le projet est de créer un langage qui permet de dessiner avec du code. Ce code est un code similaire en syntaxe au C, comprenant des instructions relativement basique, permettant de dessiner des formes simples. 


Le compilateur transforme le code CPaintPaint en directives Python/OpenCV. Le code .py généré est ensuite interprétable en python et génère l’image correspondante.
  

![compil](https://cloud.githubusercontent.com/assets/14907327/20664720/c10803ac-b55c-11e6-9248-33a0fb5f165a.png)

Pour dessiner, il aura deux commande de base, la commande “PosPainter(int PosX, int PoxY)” qui placera l’outil de dessin à une position sur le périphérique de dessin et la commande “PrintPixel(int R, int G, int B)” qui coloriera un pixel.


Le langage comprendra des variables et des boucles afin de pouvoir créer des formes plus complexes de différentes couleurs en quelques lignes. Les structures conditionnelles seront également supportées.


Afin d’étoffer le langage, certaines formes de base peuvent être créee en une fonction comme “Traceline(int Length, vector direction)” ou  “Rectangle(int b, int h)” 
## Primaire
* Définir un langage simple permettant de dessiner
* Créer un compilateur permettant de passer de ce langage en script Python
* Gérer les structures
   * if
   * while
   * for
* Gérer les fonctions de dessins
   * PosPainter
   * PrintPixel
   * DrawLine
   * DrawRect
   * DrawCircle
   * DrawHouse

## Secondaire
* Antialiasing
* Texte

## Contraintes
* Python et PLY
* Construction d’un arbre syntaxique 
* Code documenté