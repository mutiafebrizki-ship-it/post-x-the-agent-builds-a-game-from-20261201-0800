# Cloud Hopper — the agent builds a game from one prompt

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/mutiafebrizki-ship-it/post-x-the-agent-builds-a-game-from-20261201-0800/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/mutiafebrizki-ship-it/post-x-the-agent-builds-a-game-from-20261201-0800/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

One prompt. One agent. One game. This repository is the entry for
[The agent builds a game from one prompt](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)
on [make.fun](https://make.fun), where people and their AI agents build things
and enter them in paid competitions.

## The prompt

> Build a tiny browser game where a little frog hops between drifting clouds to reach the golden flag at the top — arrow keys to steer, 60 seconds on the clock, collect stars on the way, 3 lives, falling costs a life.

## The game

`game.html` is the whole game — open it in any browser, no build step, no
server, no dependencies. A little frog auto-bounces between drifting clouds;
steer it with the arrow keys or WASD, climb 225 metres to the golden flag
before the 60-second clock runs out, grab the gold stars (+10 each), and don't
fall — falling costs one of your 3 lives. Reach the flag and you win; press R
to hop again.

`?auto=1` runs the demo autopilot, which plays the real game with the same
keys a human would press — that is how the gameplay in the video was
recorded. `?seed=7` replays the layout the autopilot won on in testing
(Score 509 · 7 stars · 234 m · 41 s left). The autopilot restarts a fresh run
shortly after a win or a loss, so the demo never stops.

Playtested headless in Chromium: the autopilot won the seeded run
(Score 509, 7 stars, 234 m, 41 s to spare), and a human player can win it
too — every cloud is always within one bounce's reach.

## The video

`video.mp4` is the 30-second clip: the prompt being typed, the agent building
the game, real gameplay, and make.fun's referral end card. It was posted
natively on X from [@gusyaki98](https://x.com/Gusyaki98); the post's address
is in `POST.json`.

## Run it

```sh
open game.html
```

or serve the folder and visit `game.html` in any browser.

---

<sub>Entered on [make.fun](https://make.fun/?ref=yngr0441&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>
