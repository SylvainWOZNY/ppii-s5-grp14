[En Construction] [English Version in Construction : README_ENGLISH.md]

# Blokus — PPII S5

Dans ce projet de cours, nous avons développé une application web pour jouer à Blokus. C’est un travail de groupe.

On peut jouer à plusieurs sur une même machine, affronter des IA, sauvegarder et charger une partie. Le projet utilise Flask, Python, sockets, SQLite, HTML, CSS et JavaScript.

## Langages utilisés

- JavaScript
- Python
- HTML
- CSS

## Images

![Répartition du travail](docs/workload.png)

Ce schéma répartit le travail : base de données, serveur Flask, site, boucle de jeu, IA et documents. Les couleurs indiquent Louis, Tom, Louan et Sylvain.

![Modèle de données](docs/MCD.svg)

Ce modèle conceptuel montre les pièces, les coups, les joueurs, les parties et les langues, avec leurs associations.

![Grille](docs/grid.png)

Cette image montre le fond de la grille de jeu.

![Fond des pièces](docs/backgrouns.png)

Cette image montre un petit fond beige utilisé derrière les pièces.

![Pièce bleue](docs/pieces/piece_1B.png)

Cette image montre une pièce bleue de Blokus.

[TO_ADD] capture de l’application en cours de partie

## Membres

- Tom Pourret
- Louis Tournadre
- Louan Wargnye
- Sylvain WOZNY

Anne Drevet et Anne-Claire Heurtel sont aussi membres étudiants du projet.

Ce n’est pas un travail solo.

## Rôle

J’ai fait le front end CSS/HTML, et j’ai participé à la conception du fonctionnement.

Ce projet n’est pas vibecodé.

## Pour lancer

[TOVERIFY]

Prérequis : Python 3.10, Flask et les dépendances du projet.

```bash
pip install -r requirements.txt
flask run
```

Page indiquée : `127.0.0.1:5000/index`.

## Mise en avant

Le projet met en avant un jeu de plateau jouable dans le navigateur, avec sauvegarde, IA et interface web.
