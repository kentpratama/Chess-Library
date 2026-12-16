# Chess Library

A chess website I built myself. It started as a digital shelf for chess books, and slowly turned into a place to play, practice, and analyze games.

**Live site:** https://kentpratama.github.io/Chess-Library/

## Features

- **Play against bots** from about 400 to 2000 Elo, with bullet, blitz, and rapid time controls. The bots run on a chess engine I wrote from scratch in plain JavaScript. No Stockfish, no server.
- **Puzzles**: mate in one and mate in two, with a separate puzzle rating.
- **Game analysis**: reopen a finished game, see where it went wrong, try variations, and get an estimated accuracy.
- **Tournaments**: daily Arena and Knockout events, plus a weekly Title Cup where you can earn titles from Pawn Master up to Emperor Master. Every other participant is a bot.
- **Ratings, leaderboard, and awards** for bullet, blitz, rapid, and puzzles.
- **Profile with rating charts**: sign in with Google and your progress is saved to your account.
- **Opening book** and board and piece customization.

## How it works

The whole site is a static page: one `index.html` plus a few JSON files. There is no backend of my own.

- **Engine:** runs in a Web Worker inside the browser, so the page stays responsive while the bot thinks.
- **Saved data:** ratings, game history, and settings are stored in the browser's `localStorage`. Without an account, everything stays on your device.
- **Accounts:** sign-in and cloud sync use Firebase Authentication and Firestore. Signing in is optional, and the site works fully without it.
- **Tournaments and leaderboard:** the bots, pairings, and results are generated in the browser from a daily seed, so there are no real players involved.

## Run it locally

Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Google sign-in only works on domains that are authorized in the Firebase project, so it will not work on localhost unless you add your own Firebase config.

## Credits

Credits are the names of the people whose work this project uses. Their licenses require me to mention them.

- **Chess pieces:** Colin M.L. Burnett (GPLv2+), Alexis Luengas (Apache 2.0), Maurizio Monge (MIT), Armando Hernandez Marroquin (GPLv2+), and RhosGFX (CC0).
- **Opening data:** [Lichess chess-openings](https://github.com/lichess-org/chess-openings) (CC0).
- All opponents in tournaments and on the leaderboard are bots made for this site, not real people.

## About me

I'm Kent. I like building technical things and playing chess (around 1200 rapid on Chess.com).

- Chess.com: https://www.chess.com/member/kentdoz
- Lichess: https://lichess.org/@/Kentdoz
- LinkedIn: https://www.linkedin.com/in/christopher-kent-pratama/
- GitHub: https://github.com/kentpratama
