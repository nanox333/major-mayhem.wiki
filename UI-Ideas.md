A gallery of proposed UI changes. Each links to an issue with the full mockup. Discuss in the [mockups thread](https://github.com/nanox333/major-mayhem/discussions/78).

| Area | Proposal | Issue | File |
| --- | --- | --- | --- |
| Lobby | One big Play Daily button with countdown and streak | #68 | `screens/Lobby.tsx` |
| Draft | Team strip that fills up as you pick | #69 | `screens/Draft.tsx` |
| Draft | Pick preview: synergy and map comfort before confirming | #70 | `screens/Draft.tsx`, `game/synergy.ts` |
| Match | Momentum bar and economy state on the scoreboard | #71 | `screens/Match.tsx`, `ui/Board.tsx` |
| Results | Bracket view of the whole run | #72 | `screens/Final.tsx` |
| Sharing | Emoji-grid share card | #73 | `game/share.ts` |
| Case reel | Rarity glow, reduced-motion support | #74 | `ui/reel.ts` |
| Theme | Dark/light toggle, high contrast | #75 | `styles.css` |
| Stats | Finish charts in plain CSS | #76 | `screens/Stats.tsx` |
| Input | Keyboard shortcuts | #77 | `App.tsx` |

## Build order
Agreed in the [mockups thread](https://github.com/nanox333/major-mayhem/discussions/78):
1. Bugs: #63, #64
2. Decision clarity: #65 veto → #69 team strip → #70 pick preview
3. Results: #66 match reports, with #72 as the bracket entry point
4. Stats: #67 → #76 charts
5. Lobby #68, share grid #73

Game values such as comfort and ratings are always labelled as game values, never shown as win probability (see #65).

## Example: team strip (#69)
```
┌────┬────┬────┬────┬────┬─────┬─────┐
│IGL │AWP │ENT │LRK │SUP │COACH│BENCH│
│ ✓  │ ✓  │ ·  │ ·  │ ·  │  ·  │  ·  │
└────┴────┴────┴────┴────┴─────┴─────┘
        round 3 of 7 ▸ pick an Entry
```

## Example: share grid (#73)
```
Major Mayhem #2 🏆
Swiss 🟩🟥🟩🟩
QF 🟩 SF 🟩 GF 🟩
Draft 🎯🎯⬜🎯🎯
```

## Principles
- **Single-file build stays small.** No chart or UI libraries for these.
- **Phone first.** Every mockup must work at 375px wide ([#19](https://github.com/nanox333/major-mayhem/issues/19)).
- **Never colour alone.** Pair colour with a symbol or text ([#22](https://github.com/nanox333/major-mayhem/issues/22)).
- **Respect reduced motion.**

## More game ideas
Season mode, daily curveball rules, player comparison and sound packs are in [Ideas discussions](https://github.com/nanox333/major-mayhem/discussions/categories/ideas).
