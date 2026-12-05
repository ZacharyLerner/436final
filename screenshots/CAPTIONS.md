# GUI screenshots: captions for the project document (section 9)

1. `01_feed_logged_out.png`: Home page before choosing a user. There are no passwords; pick a user in "Logged in as".
2. `02_feed.png`: Feed for pixelpanda: reviews from the 4 users they follow, newest first (view `feed_v`, `FOLLOWS` joined with `REVIEW`).
3. `03_feed_post_review_form.png`: "Post a review" opened from the feed. The Game box suggests titles as you type (only games the user has not reviewed).
4. `04_feed_review_posted.png`: After posting: confirmation message. The app ran `INSERT INTO REVIEW` and MySQL assigned the id (AUTO_INCREMENT).
5. `05_games_search_filters.png`: Games search for titles containing "the", in genre Action, on platform PC (joins `BELONGS_TO` and `AVAILABLE_ON`; ratings from view `game_rating_v`).
6. `06_game_detail_your_review.png`: Game page for Portal 2: details, average rating, and the user's own review in an edit form (`UPDATE REVIEW`) with Delete (`DELETE FROM REVIEW`).
7. `07_game_achievement_unlocked.png`: Achievements on the game page after clicking Unlock: ✓ on the achievement and "unlocked 1 of 10" (`INSERT INTO UNLOCKS`; Re-lock runs `DELETE`).
8. `08_profile_own.png`: The user's own profile: counts from view `user_stats_v`, account settings (`UPDATE USER`, delete account with ON DELETE CASCADE), reviews with Edit/Delete.
9. `09_profile_other_followed.png`: Another user's profile after clicking Follow (`INSERT INTO FOLLOWS`); the button becomes Unfollow.
10. `10_new_user_duplicate_error.png`: Creating a user whose username already exists: the database's UNIQUE constraint rejects it and the app shows the error.
11. `11_stats.png`: Stats page (top): live results of the views and the analysis queries; further down it shows the subquery with HAVING, genre ratings and the LEFT JOIN per platform.
12. `12_people.png`: People page: every user with their activity counts (view `user_stats_v`), who follows you, and a Follow/Unfollow button on each row (`INSERT INTO FOLLOWS` / `DELETE FROM FOLLOWS`).
