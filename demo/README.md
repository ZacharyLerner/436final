# Demo: PlayLog

PlayLog is a small website for the GAME_SERVICE database: a social platform for game reviews. Every button runs a real SQL statement, so each
change can be checked in MySQL Workbench right away.

## Requirements

- MySQL 8 or newer, and a login that can create databases and users (for example `root`)
- Python 3.9 or newer
- Port 8000 free

## Setup (about 2 minutes)

1. **Load the database.** From the repository root:

       mysql -u root -p < GAME_SERVICE_all.sql > /dev/null

   Or open `GAME_SERVICE_all.sql` in MySQL Workbench and run the whole file. It creates the
   `GAME_SERVICE` database with all data, plus the MySQL user `game_app` that the app logs in as.
   Running it again resets everything to the original data.

2. **Install the Python packages:**

       cd demo
       pip3 install -r requirements.txt

3. **Configure the connection:** copy `.env.example` to `.env`. The defaults work as-is if MySQL
   runs on `localhost:3306`; change `DB_HOST` or `DB_PORT` otherwise.

       cp .env.example .env

4. **Run it:**

       python3 app.py

   Open http://localhost:8000 and pick a user in "Logged in as" (there are no passwords).
   Stop it with Ctrl+C.

On Windows use `python` and `pip` instead of `python3` and `pip3`, and `copy` instead of `cp`.

## Pages

| Page | What it does | SQL |
|---|---|---|
| Feed | Reviews by the users you follow, newest first; "Post a review" with game search | SELECT from view `feed_v`; INSERT `REVIEW` |
| Games | Search by title (with suggestions), filter by genre and platform | SELECT from view `game_rating_v` |
| Game | Details, reviews, write/edit/delete your review, unlock/re-lock achievements | INSERT/UPDATE/DELETE `REVIEW`, INSERT/DELETE `UNLOCKS` |
| People | Every user with their activity and a Follow/Unfollow button | SELECT from view `user_stats_v`; INSERT/DELETE `FOLLOWS` |
| Profile | Reviews, followers, following, achievements; follow/unfollow; change email; delete account | INSERT/DELETE `FOLLOWS`, UPDATE/DELETE `USER` |
| New user | Create a user | INSERT `USER` |
| Stats | Views and analysis queries | SELECT |

## Live demo script (about 5 minutes)

Keep the browser and MySQL Workbench (connected to `GAME_SERVICE`) side by side. After each step,
run the query shown in Workbench to see the change in the table.

Ids used below: pixelpanda = 1, speedrun_sam = 4, Portal 2 = game 3.

1. **Log in.** Pick `pixelpanda` in "Logged in as". The Feed shows only reviews from the 4 people
   pixelpanda follows.

       SELECT * FROM FOLLOWS WHERE user_id_1 = 1;

2. **Post a review from the Feed.** Click **Post a review**, type `port` in the Game box, pick
   **Portal 2**, choose 4 stars, add text, click **Post review**.

       SELECT * FROM REVIEW WHERE user_id = 1 ORDER BY review_id DESC LIMIT 1;

   `review_id` was assigned by AUTO_INCREMENT and `review_date` is today.

3. **Search games.** Go to **Games**, type `port` (suggestions appear) or use the genre and
   platform filters, click **Search**, open **Portal 2**. Your review is there and the average
   rating changed (read from the view `game_rating_v`).

4. **Edit it.** Change the rating to 2 and the text, click **Save changes**, rerun the query
   from step 2: same `review_id`, new values.

5. **Unlock an achievement.** On the same page click **Unlock** on one: a ✓ appears and the count
   reads "unlocked 1 of 10". Click **Re-lock** to undo it.

       SELECT * FROM UNLOCKS WHERE user_id = 1;

6. **Delete the review.** Click **Delete review** and confirm. Rerun the query from step 2: the
   row is gone.

7. **Follow someone.** Open **People** and click **Follow** next to speedrun_sam. Back on the
   **Feed**, their reviews appear and the count says 5 people.

       SELECT * FROM FOLLOWS WHERE user_id_1 = 1;
       SELECT * FROM feed_v WHERE follower_id = 1 ORDER BY review_date DESC;

   Click **Unfollow** on the People page to put the data back.

8. **Constraints.** In **New user**, try the username `pixelpanda`: the database rejects it
   (UNIQUE) and the app shows the error.

       SHOW CREATE TABLE REVIEW;   -- AUTO_INCREMENT, CHECK rating 1-5, UNIQUE (user, game), ON DELETE CASCADE

9. **New user and cascade delete.** Create `demo_player` (you are logged in as them), post a
   review from the Feed, then open **My profile** and click **Delete account**.

       SELECT * FROM USER WHERE username = 'demo_player';                    -- gone
       SELECT * FROM REVIEW WHERE user_id NOT IN (SELECT user_id FROM USER); -- empty: ON DELETE CASCADE

10. **Stats.** The views `game_rating_v` and `user_stats_v` and the analysis queries, live.

To reset all data afterwards, run `GAME_SERVICE_all.sql` again.

## Troubleshooting

- **"Access denied for user 'game_app'"**: `GAME_SERVICE_all.sql` hasn't been run on this MySQL
  server, or `.env` points at a different server.
- **"Can't connect to MySQL server"**: MySQL isn't running, or it isn't on the host and port in `.env`.
- **"Address already in use"**: something else is on port 8000; stop it, or change the port at
  the bottom of `app.py`.
