# NFL_Smash_27
Notorious Football League

**Notorious Smash 27** is a one-thumb arcade football game that runs in the browser and installs to an iPhone Home Screen.

## Play
Before each snap, pick one of 12 plays (your last pick stays selected), then tap the field to snap.

| Type | Plays |
| --- | --- |
| Run | Power, Sweep left, Sweep right |
| Short pass | Slants, Hooks, Mesh |
| Long pass | Go deep, Post, Corners |
| Play action | Fake post, Bootleg, Fake seam. The fake works best right after a run. |

On a pass, tap a receiver (or A, B, C) to throw. Green means open, yellow is risky, red is covered. **Run it** keeps the ball with the quarterback. After a catch you control the receiver. An interception ends the game.

Routes live in the `BOOK` list in `index.html`, so new plays are easy to add.

- **Drag** to cut left and right
- **Hurdle** (button or flick up): leap a diving tackler. Some defenders stay on their feet and catch you.
- **Stiff arm** (button): shove one tackler away. Big defenders run through it.
- **Smash** (button or tap): flatten anyone. Uses one bar of the meter.
- **Dive** (button or flick down): lunge a few extra yards, which ends the play.
- **Sideline hits**: stay near the sideline and a defender marked with a red ! lines you up. Cut inside or hurdle and he flies past, bowling over his own bench. Get caught and you're the bowling ball. About one in four of those hits cause a fumble, which ends the game, and tougher teams force more.
- Dodging or hurdling a diving tackler refills the smash meter
- Four downs to gain ten yards. Each touchdown brings a tougher team.

Keyboard: left and right to move, Up to hurdle, Down to dive, F to stiff arm, Space to snap and smash, 1 to 4 to pick a play type or throw, P to pause.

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
