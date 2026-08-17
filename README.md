# Imposter Time

A pass-the-phone party game. Everyone gets the same secret target duration — except the imposter, who gets nothing. Each player tries to hit the target on a stopwatch with **no numbers on screen**. Then you argue about who was faking.

Play it: **https://negm18.github.io/Imposter-time-game-/**

## How a round works

1. **Setup** — pick 3–12 players, 1 or 2 imposters, a target range, and how long the discussion lasts.
2. **Roles** — the phone goes around in a **random order that reshuffles every game**, so the same person doesn't always start. Crew see the target time (e.g. `9.22s`). The imposter sees `?`.
3. **Timing** — phone goes around again. Tap once to start, tap again to stop. The clock is hidden the whole time, and you never see your result — you just feel it out. Retry as many times as you like, then lock one attempt in.
4. **Discussion** — a shared countdown while everyone accuses everyone.
5. **Vote** — secretly (phone passed around) or as one group pick.
6. **Reveal** — the target, every player's actual time and how far off they were, who the imposter was, and whether the vote caught them.

The imposter wins by not getting voted out. A tied vote means nobody is ejected, so the imposter walks.

## Options

| Option | Notes |
| --- | --- |
| Players | 3–12 |
| Imposters | 2 imposters unlock at 6+ players |
| Target range | 0–10s (default), 3–8s, 5–15s, or 10–30s. The target is random within the range. |
| Discussion | 1 / 2 / 3 minutes, or untimed |
| Secret vote | On: everyone votes privately. Off: one group tap. |
| Imposter hint | Off by default. On: shows the imposter a narrow window that contains the real target — e.g. a 6.01s target might show as `5.3–8.4s`. The window is derived from the target, **not** from the range you picked, and slides randomly so the target isn't the midpoint. |

Settings are remembered on the device between games.

## Running it

It's a single `index.html` with no dependencies or build step. Open the file directly, or serve the folder:

```
python3 -m http.server 8000
```

## Deployment

Pushes to this branch trigger `.github/workflows/pages.yml`, which publishes the repo root to GitHub Pages. This requires **Settings → Pages → Source: GitHub Actions** to be set once on the repo.
