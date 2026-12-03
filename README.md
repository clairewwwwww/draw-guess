# 你画我猜 Draw & Guess

**在线玩 / Play now:** https://clairewwwwww.github.io/draw-guess/

---

## 为什么做这个游戏

我们的朋友圈里，有人只会英文，有人只会中文。一起玩普通的「你画我猜」或 skribbl.io，总有一半的人看不懂题，也打不出答案。

所以我做了这个双语版：**每个词同时有中文和英文答案，用哪种语言猜对都能得分。** 会中文的打「太阳」，会英文的打「sun」，大家在同一个房间里玩，谁也不吃亏。

## Why this game exists

Our friend group is mixed: some of us only read English, some only read Chinese. In regular Pictionary or skribbl.io, half the room can't read the word or type the answer.

So this is a bilingual version: **every word has both a Chinese and an English answer, and a correct guess in either language scores.** One friend types 太阳, another types *sun*, and both of them score in the same room.

---

## 怎么玩

1. 用手机或电脑打开上面的网址，写上名字。
2. 一个人点「创建房间」，把 4 个字母的房间号告诉大家。
3. 其他人输入房间号，点「加入」。游戏开始后也能中途加入，从 0 分算起。
4. 房主设置轮数和每轮秒数（也可以加自定义词），然后点「开始游戏」。
5. 轮到你画时，从 3 个词里选一个来画。其他人在下面输入中文或英文答案。
6. 提示：英文显示横线（一个字母一条），过一段时间会揭开几个字母；中文显示田字格（一个字一格），不给提示。
7. 答案的字数必须和提示一致才算对。越早猜对分越高，画的人也会因为每个猜对的人加分。
8. 右上角的 **EN / 中文** 按钮可以切换界面语言，只影响自己的屏幕。

## How to play

1. Open the link above on your phone or computer and enter your name.
2. One person taps **Create a room** and shares the 4-letter room code.
3. Everyone else enters the code and taps **Join**. You can also join mid-game; you start at 0 points.
4. The host sets the number of rounds and seconds per turn (and can add custom words), then taps **Start game**.
5. On your turn, pick one of 3 words and draw it. Everyone else types guesses in Chinese or English.
6. Hints: English shows one dash per letter, and a few letters are revealed as time runs out. Chinese shows one 田字格 box per character, with no letters revealed.
7. A guess only counts if it matches the hint's length. Faster guesses score more, and the drawer earns points for every correct guesser.
8. The **EN / 中文** button switches the interface language on your own screen only.

### 自定义词 / Custom words

In the lobby the host can paste words, one per line, as `中文,english`. Use `/` to add other accepted answers of the **same length**:

```
冰淇淋/冰激凌,ice cream
过山车,roller coaster/rollercoaster
```

Tick **Only use my custom words** to play with your list only.

### 小提示 / Tips

- 房主尽量别锁屏或切到别的 App，房主的手机在维持整局游戏。如果房主掉线超过约 20 秒，会自动换下一个人当房主。
  The host should keep the page open and the screen on. If the host drops for about 20 seconds, the next player takes over automatically.
- 有人断网或切出去再回来，会自动补上漏掉的画。
  If someone's network drops or they switch apps, the drawing re-syncs automatically when they come back.
- 首页右下角显示版本号（如 v12）。更新后大家刷新一下，确认版本一样。
  The home screen shows a version number (e.g. v12). After an update, everyone should refresh and check they're on the same version.

---

## Deploying

The whole game is one file: `index.html` (HTML + CSS + JS, no build step).

**GitHub Pages (current setup):**
1. Put `index.html` in the repo root.
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)` → Save.
3. The site goes live at `https://<username>.github.io/<repo>/` after a minute or two.
4. To update, replace `index.html` and commit. GitHub Pages caches pages for up to about 10 minutes, so hard-refresh (Cmd/Ctrl + Shift + R). Bump the `vN` label on the home screen with each release.

**Run locally:** open `index.html` in a browser, or run `python3 -m http.server` in the folder and visit `http://localhost:8000`.

Any static host works (Netlify, Vercel, Cloudflare Pages). There is no server code.

External resources loaded from CDN:
- `mqtt@5.15.1` (unpkg): the connection layer
- Google Fonts: Fredoka, ZCOOL KuaiLe

---

## How it works (for contributors)

### Networking

- There is no backend of our own. All clients connect to the public MQTT broker `wss://broker.emqx.io:8084/mqtt`, so play works across any networks (Wi-Fi, cellular, different cities).
- A room with code `ABCD` uses topics under `clairew-drawguess/v1/abcd/`:
  - `.../h`: heartbeat/presence, `{id, p:{name}}` every 3 s; `{id, bye:1}` on leave (also the MQTT will message). A peer is dropped after 20 s of silence.
  - `.../m`: game events, `{t: topic, d: data, p: senderId}`.
- `makeRoom(code)` wraps this in a small API: `emit`, `on`, `presence`, `onPeers`, `leave`, plus the `onClose` / `onBack` hooks for network loss and recovery.

### Host-authoritative state

The host owns the shared state `S` and broadcasts all of it on every change, and every 1.5–3 s:

```
S = { host, phase: 'lobby'|'choose'|'draw'|'reveal'|'end',
      players:[{id,name,score,off}], rounds, time, round, drawer, turn,
      drawn:[ids drawn this round], left(ms), mask:{en,zh,n}, reveal:{zh,en}, got:[ids] }
```

Host-only data (the secret word, the choices, timers, revealed letter positions) lives in `H`.

| topic | from | purpose |
|---|---|---|
| `st` | host | full state broadcast |
| `sc` | host | secret to the drawer only: `{to, choices}` or `{to, word}` |
| `ctl` | drawer | `{a:'pick', i}` picks one of the 3 words |
| `gs` | anyone | a guess or chat line `{t}`; the host checks it with `isMatch()` |
| `ch` | host | chat to display (`k:'sys'|'ok'|…`); optional `to:[ids]` for lines only the drawer and correct guessers can see |
| `dr` | drawer | strokes `{id,c,w,p:[x,y,…]}` (coords 0–1000 × 0–750), `{undo}`, `{clear}`, `{sync:[strokes], push}` |
| `rq` | anyone | asks the drawer for a full `{sync}` (late join, tab resume, reconnect) |

**Turn flow** (the host's 300 ms tick): `nextTurn()` → `choose` (15 s) → `startDraw()` → `draw` → `endTurn()` → `reveal` (5 s) → the next player not yet in `S.drawn`. When everyone has drawn, `round` goes up; after `rounds` rounds the phase becomes `end`.

**Host failover:** if the host is silent for 20 s, the first online player in `S.players` takes over. `S.drawn` keeps the turn order. If two hosts ever overlap, the one with the higher `turn` (lower id on a tie) wins and the other steps down.

**Players who drop** are marked `off` (shown greyed out). They keep their score, are skipped as drawer, and don't block the "everyone guessed" check.

### Rules in code

- **Matching (`isMatch`)** ignores case, spaces and punctuation. A guess must equal one accepted answer exactly. `parseW()` keeps only alternatives with the same length as the first one (characters for Chinese, letters for English), so answers always fit the hint.
- **Hints:** English only. `maxH = min(4, max(1, floor(n/3)), n-2)` letters, revealed between 30% and 90% of the turn. No hints for words of 2 letters or fewer.
- **Scoring:** guesser gets `max(50, 300 × timeLeft / turnTime)`; drawer gets +60 per correct guesser.

### UI language

All UI strings are in `TX.zh` / `TX.en`; `t(key, …args)` looks them up, and `applyLang()` fills the `[data-t]` / `[data-tp]` elements. The choice is saved in `localStorage` (`dg-lang`); the first visit follows the browser language.

### Known limits

- The broker is public, so anyone who knows a room code could read its messages. Fine for a party game; don't send private info.
- Clients trust the host; there is no anti-cheat.
- Mobile browsers pause background tabs. A locked phone goes `off` until it comes back.
- Guesses sent while offline are not re-sent.
