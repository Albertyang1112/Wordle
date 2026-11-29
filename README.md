# Wordle Clone

A full-stack Wordle-style word game built with Flask, MySQL, and plain JavaScript. Players get six tries to guess a random five-letter word. Players who sign in also get their stats saved: games played, wins, current and best streak, and a chart of how many guesses each win took.

Built in September 2023.

<!-- Add a screenshot or GIF of a game in progress and the stats popup here, e.g.
![Gameplay](docs/gameplay.gif) -->

## Features

- **Gameplay:** type on your keyboard or click the on-screen keyboard. Tiles flip to show green (right letter, right spot), yellow (right letter, wrong spot), or gray (not in the word), and the on-screen keyboard is colored to match.
- **Random words:** each game pulls a new five-letter target word from [Random Word API](https://random-word-api.herokuapp.com/).
- **Accounts:** sign up and sign in, with passwords hashed using bcrypt. Sign-up is checked on the server for name length, email format, password length, password strength (upper, lower, number, special character), matching confirmation, and duplicate emails.
- **Stats:** for signed-in players, every game updates played, wins, current streak, and max streak in MySQL. The stats popup shows a Chart.js bar chart of the guess distribution.
- **Guest play:** you can play without an account; stats just aren't saved.

## Tech Stack

| Layer | Tools |
|---|---|
| Back end | Python 3.11, Flask 2.3, Flask-Bcrypt, PyMySQL |
| Database | MySQL 8, modeled in MySQL Workbench (`wordle.mwb`) |
| Front end | HTML (Jinja templates), CSS, JavaScript, Bootstrap 5, Chart.js, toastr, Animate.css |

## Project Structure

```
server.py                       # Entry point: starts the Flask app
flask_app/
  __init__.py                   # Flask app, bcrypt, database name
  config/mysqlconnection.py     # MySQL connection and query helper
  controllers/
    controller_user.py          # Home, game page, sign up, sign in, log out
    controller_score.py         # Save wins/losses and return stats as JSON
  models/
    model_user.py               # User queries and sign-up validation
    model_score.py              # Score queries
  templates/                    # home.html, wordle.html
  static/                       # CSS, JavaScript game logic, images
wordle.mwb                      # MySQL Workbench model of the database
```

## Running It Locally

### Prerequisites

- Python 3.11 or newer
- MySQL Server 8 (MySQL Workbench is optional but handy)
- An internet connection, since the game loads its word and its front-end libraries from online sources

### 1. Get the code

```
git clone https://github.com/Albertyang1112/Wordle.git
cd Wordle
```

### 2. Create the database

Run this in MySQL Workbench or the `mysql` command-line client:

```sql
CREATE DATABASE IF NOT EXISTS wordle_db;
USE wordle_db;

CREATE TABLE users (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(45),
  email VARCHAR(45),
  password VARCHAR(255),
  played INT,
  won INT,
  streak INT,
  max_streak INT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE scores (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  guesses INT,
  user_id INT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX fk_attempts_users_idx (user_id),
  CONSTRAINT fk_attempts_users FOREIGN KEY (user_id) REFERENCES users (id)
);
```

You can also open `wordle.mwb` in MySQL Workbench and use **Database > Forward Engineer** to create the same tables.

### 3. Point the app at your MySQL server

Open `flask_app/config/mysqlconnection.py` and set `user` and `password` to your own MySQL login.

### 4. Install the Python packages

With pipenv:

```
pipenv install
pipenv shell
```

Or with a virtual environment and pip:

```
python -m venv venv
venv\Scripts\activate          # on macOS/Linux: source venv/bin/activate
pip install flask pymysql flask-bcrypt cryptography
```

If you use pipenv and see an error that mentions `cryptography` when the app connects to MySQL, run `pipenv install cryptography`. MySQL 8's default sign-in method needs it.

### 5. Start the app

```
python server.py
```

Then open **http://localhost:5000** in your browser. Press Ctrl+C in the terminal to stop the server.

## Testing It

There are no automated tests yet, so this is a manual checklist. **Tip:** the target word is printed in the browser console (F12 > Console), so you can win or lose on purpose.

**Home page**
1. Open http://localhost:5000. The logo, title, **How to Play**, and **Play** buttons appear.
2. Click **How to Play**. The rules popup opens, and the X closes it.

**Playing as a guest**
1. Click **Play**.
2. Type letters on your keyboard, then click letters on the on-screen keyboard. Both fill the current row. Backspace (or ←) removes a letter.
3. Press Enter with fewer than five letters. A "Not enough letters!" message appears.
4. Enter a five-letter guess. The tiles flip and turn green, yellow, or gray, and the on-screen keyboard keys change to match.
5. Guess the word from the console. A popup says "Good job! You got it in N guesses."
6. Click **Play Again**. A new board loads with a new word.

**Signing up and signing in**
1. Click **Sign In**, then **Sign up?**.
2. Try a name under 2 characters, a bad email, a weak password, and mismatched passwords. Each one should be rejected, and you stay signed out.
3. Sign up with valid details, for example a password like `Test123!`. Your name appears in the top bar with a **Logout** button.
4. Try signing up again with the same email. It should be rejected.
5. Log out, then sign in with the right password. You're signed back in. Sign in with a wrong password, and you stay signed out.

**Stats (signed in)**
1. Win a game. The stats popup shows Played, Wins, Current Streak, and Max Streak, plus a bar chart with the bar for this game's guess count highlighted.
2. Lose a game by making six wrong guesses. The popup shows the word, Played goes up by 1, Wins stays the same, and Current Streak resets to 0. (This step currently fails because of the first issue under Known Issues.)
3. Check the database:
   ```sql
   SELECT id, name, email, played, won, streak, max_streak FROM wordle_db.users;
   SELECT * FROM wordle_db.scores;
   ```
   Passwords should be stored as bcrypt hashes (starting with `$2b$`), never as plain text.

## Known Issues

- After a loss, the code also calls `/saveScoreWin`, so a loss is counted as a win too: Played and Wins both go up, and the streak doesn't stay at 0.
- Guesses aren't checked against a dictionary yet. `validWord()` calls the Free Dictionary API, but it's `async` and its result isn't awaited, so any five letters are accepted.
- Sign-up and sign-in error messages are flashed on the server but never shown on the page.
- Password fields use `type="text"` instead of `type="password"`.

## Future Improvements

- Load the database login and Flask secret key from environment variables instead of source files.
- Fix the issues above.
- Add a daily word that's the same for every player, plus a share button.
- Add automated tests for the routes and the user model.
