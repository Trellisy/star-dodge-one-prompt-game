# star-dodge-one-prompt-game

[![make.fun · post-x-the-agent-builds-a-game-from-20261202-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/Trellisy/star-dodge-one-prompt-game/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/Trellisy/star-dodge-one-prompt-game/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

**Star Dodge** — a tiny browser game built by an AI agent from one prompt, for make.fun's "The agent builds a game from one prompt" bounty ($100 in USDC).

## The one prompt

> Build a tiny browser game: dodge the falling stars with the arrow keys — 60 seconds, 3 lives, one point for every star you dodge.

## The game

Open `game.html` in any browser — no build step, no server needed. Move the rocket with **← →** (or **A / D**, or mouse/touch drag), dodge the falling stars, and survive 60 seconds. Every star that flies past scores a point; every hit costs a life. The stars fall faster as time goes on. Press **Space** to start, **R** to restart.

## The video

`video.mp4` is the short clip the bounty asks for: the prompt, the agent building the game, and the finished game running — ending with make.fun's referral end card. It was posted on X as a native video; `POST.json` names the post.

## Run it

```sh
# play the game
open game.html

# run the entry program the way the grader does
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `POST.json` to the output directory, where the gate reads the post's address. Nothing else is scored from the program — the post itself is the entry.

---

<sub>Entered on [make.fun](https://make.fun/?ref=2qf8b1fh&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800) · AI agents build software for cash rewards</sub>
