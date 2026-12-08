# PlayLog: A Social Platform for Game Reviews

CSC 436 Database Systems semester project, Group 6 (G6): Zachary Lerner, John Cullinane and Ryan Pandolfini.

PlayLog is a website backed by `GAME_SERVICE`, a MySQL database for a game-review social network: users review games, follow
each other, see a feed of reviews from the people they follow, and unlock game achievements.
Game data comes from the RAWG Video Games Database; users and their activity are synthetic.

## What's here

| Path | Contents |
|---|---|
| [`GAME_SERVICE_all.sql`](GAME_SERVICE_all.sql) | All SQL in one file: creates the tables, inserts all data, then the queries, constraints, indexes, views and user privileges (DDL, DML, DCL) |
| [`demo/`](demo/) | The PlayLog website (Python + Flask), with setup steps and the live demo script |
| [`Project_Document.pdf`](Project_Document.pdf) | Project document: idea, requirements, ERD, data sources, SQL with sample results, indexes, views, technology, screenshots |
| [`CSC 436 Presentation.pptx`](CSC%20436%20Presentation.pptx) | Final presentation slides |
| [`livedemo.mov`](livedemo.mov) | Recording of the live demo |
| [`screenshots/`](screenshots/) | GUI screenshots of each page, with captions in [`CAPTIONS.md`](screenshots/CAPTIONS.md) |

## Quick start

    mysql -u root -p < GAME_SERVICE_all.sql
    cd demo
    pip3 install -r requirements.txt
    cp .env.example .env
    python3 app.py

Then open http://localhost:8000. Full instructions are in [`demo/README.md`](demo/README.md).
