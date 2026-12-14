Pixel Heart - version responsive + images WebP
=============================================

Ce qui a change
---------------
1. Responsive : les pages menu, choix du personnage et jeu s'adaptent
   au telephone, a la tablette et au PC. La zone de jeu garde son
   format 2:1 (1100x550 sur PC) et se reduit sur petit ecran.
   Les personnages, le coeur, le score et le timer se reduisent aussi.
   La vitesse et les positions restent proportionnelles si on
   redimensionne la fenetre pendant la partie.
2. Controles tactiles : sur telephone/tablette, un pave directionnel
   apparait sous la zone de jeu (un pave en Solo, deux en Duo :
   Player 1 a gauche, Player 2 a droite). En paysage sur telephone,
   les paves se placent en bas a gauche et a droite de l'ecran.
   Le clavier (fleches et WASD) marche toujours comme avant.
3. Images WebP : toutes les images .png et .jpeg sont converties en
   .webp avec le meme nom (exemple : pixelCoeur.png -> pixelCoeur.webp).
   Poids total des images : 13,22 Mo -> 1,41 Mo (-89 %).
   Tous les liens dans le HTML/CSS/JS sont deja mis a jour.
   Note : Veiw.webp et pixelff.webp ne sont utilises dans aucune page,
   ils sont convertis quand meme, tu peux les supprimer si tu veux.

Comment mettre a jour ton projet
--------------------------------
1. Decompresse ce zip et copie tous les fichiers dans ton dossier
   C:\Users\pc\Documents\JeuxPixel (remplace les anciens fichiers).
2. Supprime les anciennes images .png et .jpeg du dossier
   (sinon elles restent dans le repo pour rien).
   Dans PowerShell, dans le dossier du jeu :
       Remove-Item *.png, *.jpeg
3. Ce fichier README-RESPONSIVE.txt est juste une explication,
   tu peux le supprimer avant le commit si tu ne veux pas le garder.
4. Ensuite, dans le dossier du jeu :
       git add .
       git commit -m "Responsive + images WebP"
       git push
5. Netlify va redeployer automatiquement apres le push.
   Attends la fin du deploiement, puis teste sur ton telephone
   (portrait et paysage). Si l'ancien affichage reste, vide le cache
   du navigateur ou ouvre le site en navigation privee.

A verifier sur ton telephone
----------------------------
- Le menu et le choix du personnage tiennent dans l'ecran.
- En partie, le pave tactile deplace bien le personnage
  (teste aussi les diagonales : deux boutons en meme temps).
- En Duo, les deux paves marchent en meme temps (deux joueurs).
- Le score et le timer restent lisibles.
