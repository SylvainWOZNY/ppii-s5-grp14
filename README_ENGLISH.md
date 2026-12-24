# Blokus — PPII S5

[Under construction] [French version: README.md]

In this course project, we developed a web application for playing Blokus. This is a group project.

Players can play together on the same machine, face AIs, and save and load a game. The project uses Flask, Python, sockets, SQLite, HTML, CSS, and JavaScript.

## Languages used

- JavaScript
- Python
- HTML
- CSS

## Images

![Work breakdown](docs/workload.png)

This diagram splits the work: database, Flask server, website, game loop, AI, and documents. The colours mark Louis, Tom, Louan, and Sylvain.

![Data model](docs/MCD.svg)

This conceptual model shows the pieces, the moves, the players, the games, and the languages, with their relationships.

![Grid](docs/grid.png)

This image shows the background of the game grid.

![Piece background](docs/backgrouns.png)

This image shows a small beige background used behind the pieces.

![Blue piece](docs/pieces/piece_1B.png)

This image shows a blue Blokus piece.

[TO_ADD] screenshot of the application during a game

## Members

- Tom Pourret
- Louis Tournadre
- Louan Wargnye
- Sylvain WOZNY

Anne Drevet and Anne-Claire Heurtel are also student members of the project.

This is not a solo project.

## Role

I built the CSS/HTML front end, and I took part in designing how the application works.

This project was not vibe-coded.

## How to run

[TOVERIFY]

Requirements: Python 3.10, Flask, and the project dependencies.

```bash
pip install -r requirements.txt
flask run
```

Page listed: `127.0.0.1:5000/index`.

## Highlights

The project presents a board game playable in the browser, with saving, AI, and a web interface.
