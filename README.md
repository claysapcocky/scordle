# Scordle

A standalone daily word gauntlet. Start with ten shared guesses, solve a five-letter word, and carry every unused guess into the next word. The run ends when the guess bank reaches zero.

## Play

Open `index.html` in a modern browser, or serve the `scordle` folder as a static website. No build step or package installation is needed. Physical keyboard input supports A–Z, Enter, and Backspace; the on-screen keyboard also works.

Today's run and personal best are saved in browser storage. Progress stays on the device and browser where you play.

## Linkup

Open `linkup.html` from the Scordle home page to play Linkup, an original word-grouping game. Find four groups of four words. The 10-strike gauntlet carries remaining strikes into each new board; Unlimited mode keeps serving new boards without a strike cap. Game modes save separately in browser storage.

## Movidle

Open `movidle.html` to guess a movie from short video clues. A six-guess gauntlet carries unused guesses forward when you solve a movie; Unlimited mode keeps a running score. The current starter set streams classic films hosted on Wikimedia Commons. Clip sources and licensing details are linked in the game after you solve each title.

## Word list

Guesses are checked against a bundled set of 6,500+ five-letter entries generated from the US SCOWL spelling list. The answer pool remains separately curated. The list's copyright and permission notice is in [WORDLIST-LICENSE.txt](WORDLIST-LICENSE.txt); source: [en-wl/wordlist-diff](https://github.com/en-wl/wordlist-diff), release `rel-2026.02.25`.
