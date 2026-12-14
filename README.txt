# Pixel Heart

Petit jeu d'arcade en pixel art, jouable directement dans le navigateur, en solo ou à deux joueurs sur le même clavier.

**▶ Jouer en ligne :** https://pixelheartgame.netlify.app/

## Le jeu

Un cœur apparaît à un endroit aléatoire de la carte. Attrape-le avant la fin du temps pour marquer des points : à chaque cœur attrapé, il réapparaît ailleurs. Une partie dure **60 secondes**, et le score final s'affiche à la fin.

- **Mode Solo** : un joueur, au choix parmi 3 personnages (ZTTNRKZ, KAIDOU, HMZ)
- **Mode Duo** : deux joueurs sur le même écran, chacun avec son personnage et son score

## Contrôles

| Mode | Joueur 1 | Joueur 2 |
|---|---|---|
| Solo | Flèches du clavier | — |
| Duo | Touches **W A S D** | Flèches du clavier |
| Mobile / tablette | Boutons directionnels tactiles à l'écran | Boutons directionnels tactiles à l'écran |

## Niveaux (Stages)

| Stage | Points par cœur | Le cœur change de place toutes les |
|---|---|---|
| Stage 1 | 100 | 7 secondes |
| Stage 2 | 200 | 5 secondes |
| Stage 3 | 300 | 3 secondes |

Plus le stage est élevé, plus le personnage se déplace vite et plus les cœurs rapportent de points, mais ils restent moins longtemps au même endroit.

## Technologies

- **HTML5** et **CSS3** (mise en page responsive : ordinateur, tablette et téléphone)
- **JavaScript** avec **jQuery** : déplacements, collisions, minuteur, scores et gestion des niveaux
- Images au format **WebP** pour un chargement rapide
- Effets sonores en MP3
- Déployé sur **Netlify**, avec déploiement automatique à chaque push sur GitHub

## Lancer le jeu en local

Aucune installation n'est nécessaire : ouvrir `index.html` dans un navigateur, ou servir le dossier avec un serveur local (par exemple l'extension Live Server de VS Code).

## Auteur

**Zakaria Nait Tizi** — [GitHub](https://github.com/zttnrkz)
