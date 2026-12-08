# ধনী হওয়ার মজার খেলা — Prototype

A starter browser game built with React, TypeScript and Vite.

## Requirements
- Node.js LTS (18+ recommended)
- npm
- Chrome / Edge / Firefox

## Run locally
1. Extract the ZIP.
2. Open the extracted `dhoni-hobar-mojar-khela` folder in VS Code.
3. Open Terminal in VS Code.
4. Run:

```bash
npm install
npm run dev
```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Build
```bash
npm run build
npm run preview
```

## Current prototype features
- Responsive classic-inspired board interface
- Local pass-and-play for 2–8 players
- Dice rolling and turn switching
- Demo property purchase and rent
- Basic bonus, tax and chance spaces

## Important limitations
- This is a playable starter prototype, not a complete recreation of the original Bangladeshi board game.
- Board spaces, prices and rules are placeholder demo data. Replace them using photos/rulebook of the original game.
- Online multiplayer is shown as a planned mode but does not connect players yet.
- PWA installation configuration and server are not yet implemented.

## Next development steps
1. Confirm the original board layout, property names, prices and rules.
2. Complete all board spaces and movement rules.
3. Add trade, buildings, mortgages and bankruptcy.
4. Add server-authoritative Socket.IO rooms for online multiplayer.
5. Add PWA manifest, service worker and install testing.
