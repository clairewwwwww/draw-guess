# 你画我猜 Draw & Guess

A bilingual (Chinese / English) skribbl-style drawing game for phones.
Every word has Chinese and English answers; a correct guess in either language scores.

Play: https://clairewwwwww.github.io/draw-guess/

## Files

Everything lives in `index.html` (HTML + CSS + JS, no build step).
External scripts loaded from CDN:
- `mqtt@5.15.1` (unpkg): connection layer
- Google Fonts: Fredoka, ZCOOL KuaiLe

To run locally, open `index.html` in a browser, or serve the folder with `python3 -m http.server`.

## How multiplayer works

- No backend of our own. All clients connect to the public MQTT broker `wss://broker.emqx.io:8084/mqtt`.
- A room with code `ABCD` uses topics under `clairew-drawguess/v1/abcd/`:
  - `.../h`: heartbeat/presence, `{id, p:{name}}` every 3 s; `{id, bye:1}` on leave (also the MQTT will message). A peer is dropped after 20 s of silence.
  - `.../m`: game events, `{t: topic, d: data, p: senderId}`.
- `makeRoom(code)` wraps this in a small API: `emit(topic, data)`, `on(topic, fn)`, `presence(patch)`, `onPeers(fn)`, `leave()`.

### Host-authoritative game

The room creator is the host and owns the game state `S`:

```
S = { host, phase: 'lobby'|'choose'|'draw'|'reveal'|'end', players:[{id,name,score,off}],
      rounds, time, round, drawer, turn, left(ms), mask:{en,zh,n}, reveal:{zh,en}, got:[ids] }
```

Host-only data (the secret word, choices, timers) is in `H`.

Event topics:

| topic | from | purpose |
|---|---|---|
| `st` | host | full state broadcast (on every change + every 1.5–3 s) |
| `sc` | host | secret to the drawer only: `{to, choices}` or `{to, word}` |
| `ctl` | drawer | `{a:'pick', i}` picks one of the 3 words |
| `gs` | anyone | a guess / chat line `{t}`; host checks it with `isMatch()` |
| `ch` | host | chat to display: `{k:'sys'|'ok'|..., ...}`, optional `to:[ids]` for private lines |
| `dr` | drawer | stroke batches `{id,c,w,p:[x,y,...]}` (coords 0–1000 × 0–750), `{undo}`, `{clear}`, `{sync:[strokes]}` |
| `rq` | late joiner | asks the drawer to send `{sync}` with the current picture |

Turn flow (host's `setInterval` tick): `nextTurn()` → `choose` (15 s) → `startDraw()` → `draw` (S.time s, English letter hints at 50% and 25%) → `endTurn()` → `reveal` (5 s) → next drawer. After every player has drawn, the round goes up; after `S.rounds` rounds the game goes to `end`.

If the host disappears for 20 s, the first remaining player in `S.players` becomes host (`onPeers`).

## Scoring

- Guesser: `max(50, 300 × timeLeft / turnTime)`
- Drawer: +60 for each correct guesser
- `isMatch()` ignores case, spaces and punctuation and accepts English plurals. Alternatives are written as `兔子/兔,rabbit/bunny` in the `RAW` word list.

## UI language

`TX.zh` / `TX.en` hold all UI strings; `t(key, ...args)` looks them up. The `[data-t]` / `[data-tp]` attributes are filled by `applyLang()`. The choice is stored in `localStorage` (`dg-lang`).

## Known limits

- The broker is public: anyone who knows a room code could read its messages. Fine for a party game; don't send private info.
- The host is trusted; clients don't validate state.
- Mobile browsers throttle background tabs, so a locked phone may go grey (`off`) and come back.
- Bump the `vN` label on the home screen when deploying, so players can tell their browser isn't serving a cached old copy.
