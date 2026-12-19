# woggle like Boggle but on the web

A small, mobile-friendly Boggle-style word game that can be hosted on GitHub Pages.

## Play

Open the published page in a phone or desktop browser. Tap neighboring letters to form a word, then tap **Submit word**. Each cell can only be used once in a word. Words must be at least three letters long.

The game checks submitted words using the Dictionary API, so word validation requires an internet connection.

## Share a board

Tap **Share board** to copy a link containing the current board's seed. Anyone opening that link gets the same tiles and can play their own round. Players can compare scores afterward; the game does not sync scores or provide a shared leaderboard.

## Scoring

- 3–4 letters: 1 point
- 5 letters: 2 points
- 6 letters: 3 points
- 7 letters: 5 points
- 8 or more letters: 11 points
