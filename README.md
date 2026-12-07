# Salle de jeux

Une plateforme de **six mini-jeux originaux** jouables directement dans le navigateur, au clavier, à la souris ou au doigt.
Tout tient dans un seul fichier `index.html` : **HTML, CSS et JavaScript pur, sans aucune bibliothèque ni framework.**

## Les jeux

| Jeu | Principe | Contrôles |
| --- | --- | --- |
| **Serpent** | Mange, grandis, ne te mords pas la queue. La vitesse augmente à chaque fruit. | Flèches, ZQSD, glisser, croix tactile |
| **Casse-briques** | Pulvérise les rangées de briques, 3 vies, niveaux de plus en plus rapides. | Souris, doigt, flèches, Espace |
| **Mémoire** | Retrouve les 8 paires. +25 par paire, −5 par erreur. | Clic / toucher |
| **Réflexe** | 30 secondes pour toucher un maximum de cibles qui rétrécissent. Plus tu es rapide, plus tu marques. | Clic / toucher |
| **Écho** | Mémorise une séquence de couleurs et de sons qui s'allonge à chaque tour. | Clic, touches 1 à 4 |
| **Morpion** | Enchaîne les manches contre l'ordinateur (minimax). Une défaite et la série s'arrête. | Clic / toucher |

## Fonctionnalités

- Records sauvegardés pour chaque jeu (`localStorage`) et compteur de parties jouées
- Une adresse par jeu (`#serpent`, `#morpion`…) pour partager un lien direct
- Sons générés à la volée avec la **Web Audio API**, et un bouton pour couper le son
- Effets visuels faits main : particules, traînées lumineuses, tremblement d'écran, cartes qui se retournent en 3D, confettis quand tu bats un record
- Serpent animé en continu entre les cases (interpolation), console dessinée en CSS avec un écran façon rétro
- Interface responsive : ordinateur, tablette et téléphone, avec contrôles tactiles
- Accessible au clavier : focus visible, Échap pour revenir à l'accueil, animations réduites si le système le demande

## Côté technique

Chaque jeu est un module autonome qui s'appuie sur une **petite API commune** fournie par la plateforme :

```js
api.loop(dt => { /* boucle de jeu avec delta-time */ })
api.keys({ ArrowUp: () => ... })   // contrôles clavier
api.swipe(canvas, (dx, dy) => ...) // gestes tactiles
api.canvas(480, 480)               // canvas net sur écrans haute densité
api.score(n); api.over(n)          // score en direct, fin de partie et record
```

La plateforme nettoie automatiquement les écouteurs, les minuteurs et les animations à chaque partie. Ajouter un jeu revient donc à écrire un seul objet `{ name, desc, icon, play(root, api) }`.

Quelques points intéressants :
- **Collisions cercle–rectangle** et rebond dont l'angle dépend du point d'impact sur la raquette (Casse-briques)
- **Minimax** pour l'IA du Morpion, volontairement imparfaite pour rester battable
- **File de directions** dans le Serpent, pour qu'un double appui rapide ne soit jamais perdu
- Rendu **Canvas 2D** pour les jeux d'action, **DOM + CSS** pour les jeux de plateau

## Lancer le projet

Aucune installation : ouvre `index.html` dans un navigateur.
