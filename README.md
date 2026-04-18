# 🎮 Tamapets — Multiplayer Race Tamagotchi

## Stack
- **Frontend**: Vanilla HTML + CSS + ES6 modules (no bundler needed)
- **Backend**: Node.js + Express + Socket.io
- **Deploy**: Render (Web Service)

## Project Structure
```
tamagotchi/
├── server/
│   └── index.js          # Express + Socket.io server
├── public/
│   ├── index.html         # Main HTML
│   ├── css/
│   │   ├── main.css       # Layout + components
│   │   └── themes.css     # Race themes (goblin/human/elf)
│   └── js/
│       ├── main.js        # Entry point
│       └── modules/
│           ├── races.js       # Race config (food, speech, shop items)
│           ├── petState.js    # Pet stats + localStorage persistence
│           ├── feedGame.js    # Feed minigame (canvas)
│           ├── playGame.js    # Reaction minigame (canvas)
│           ├── shop.js        # Shop UI
│           ├── lobby.js       # Socket.io lobby/multiplayer
│           └── ui.js          # Toast, stat bars, pet sprite
└── package.json
```

## Local Dev
```bash
npm install
npm run dev     # nodemon auto-reload
# Visit http://localhost:3000
```

## Deploy to Render
1. Push to GitHub
2. New Web Service → connect repo
3. Build command: `npm install`
4. Start command: `npm start`
5. Environment: Node
6. Done! Render provides WebSocket support out of the box.

## Multiplayer Flow
1. Player A picks race, opens Multiplayer, creates lobby → gets 6-char code
2. Player A shares the code
3. Player B enters the code → joins the same room
4. Host picks the minigame and hits **Start Game**
5. All players get the same minigame simultaneously
6. Each player's score is submitted on finish
7. Server averages all scores → everyone gets the same coin/XP reward

## Expanding
- Add more minigames: add a new `XxxGame.js`, import in `main.js`, add option to `lobby-game-type` select
- Add new races: add to `races.js` and a new theme block in `themes.css`
- Add new rooms: add a "Rooms" button, track `currentRoom` in petState
- Persist data server-side: swap `lobbies` Map for MongoDB/Redis

## Race Themes
| Race   | Food        | Drink       | Theme       |
|--------|-------------|-------------|-------------|
| Goblin | 🐀 Rats     | 🪣 Swamp Brew | Dark green  |
| Human  | 🍞 Bread    | 🍺 Ale       | Warm gold   |
| Elf    | 🍇 Moonberries | 🍷 Wine   | Deep blue   |
