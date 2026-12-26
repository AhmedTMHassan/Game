# Game Hub

Eight multiplayer games in one page: Word Ladder, Footballer Letters, Club Nation Position, Last Man Standing, Emoji Guess, Quiz Night, Snippet and Name Every Country.

Upload all files in this folder to the root of your GitHub Pages repo:

- index.html – the whole hub
- words.json – word list for Word Ladder
- footballers.json – footballer names for the Footballer Letters autocorrect
- cnp.json – about 25,000 players with clubs, nations and positions for Club Nation Position (from Transfermarkt)
- quiz_easy.json, quiz_medium.json, quiz_hard.json, quiz_gen.json – Quiz Night questions (Open Trivia DB and OpenTriviaQA, CC BY-SA 4.0)
- countries-50m.json – world map for Name Every Country

Online play is browser-to-browser through PeerJS. Whoever creates a lobby hosts it in their tab, so that tab must stay open while the game runs.
