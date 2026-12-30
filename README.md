# NFL_Smash_27
Notorious Football League

**Notorious Smash 27** is a one-thumb arcade football game that runs in the browser and installs to an iPhone Home Screen.

## Play
- **Drag** to cut left and right
- **Flick up** or **tap** to smash through a tackler
- **Dodge a dive** to refill the smash meter
- Four downs to gain ten yards. Each touchdown brings a tougher team.

Keyboard: arrow keys to move, Space to snap and smash, P to pause.

## Put it on an iPhone
1. Open the game's GitHub Pages address in Safari.
2. Tap **Share**, then **Add to Home Screen**.

It opens full screen with its own icon, and works offline after the first load.

## Files
| File | What it does |
| --- | --- |
| `index.html` | The whole game: layout, rendering, rules, sound |
| `manifest.webmanifest`, `icons/` | App name and Home Screen icon |
| `sw.js` | Offline support |

No build step and no dependencies. To run locally: `python3 -m http.server`, then open http://localhost:8000.

All teams are fictional. This project isn't affiliated with the National Football League.
