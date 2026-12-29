<div align="center">

**Live in-match intelligence for VALORANT — see every player's rank, peak, K/D, win-rate, smurf risk, full skin inventory and party before the round even starts.**

Reads your **local VALORANT client** in real time and renders it as a slick web dashboard, a colour-coded terminal scoreboard, and your **Discord status** — plus **appear offline**, your **collection value**, **rank/RR history**, an interactive **lineup lab**, a **209-crosshair studio**, a **647-player sensitivity lab**, an instalock helper, a cross-session encounter log, and a VALORANT chat **ASCII art studio**.


</div>

---


## ✨ Features

### 🎯 Live in-match scoreboard
- **Every player, both teams** — pulled live from the local client the moment you hit Agent Select or load in.
- **Rank, RR & leaderboard place**, current act + **peak rank with the act it was hit** (`V26 Act 1`), and previous-act rank.
- **K/D and HS%** — competitive-aware: in a ranked game these aggregate the player's **last 5 competitive matches**; in other modes, their most recent game.
- **Win-rate & games** for the active act.
- **Account level** (recovered from match history even when the client hides it).
- **Party detection** — colour-coded groups so you instantly see the 3-stack on the enemy team.
- **Per-team averages** — avg rank, avg K/D, avg WR, smurf count, and a live **win-probability** bar.

### 🫥 Appear offline
Launch VALORANT and show up **offline** to your friends — no third-party binary, built from scratch.
- Pick how you appear: **offline / away / mobile** (or back to **online**), from the app or the website.
- Switch anytime without relaunching — change it in-app, or message the pinned **"Sightline Active"** friend in-game (`offline`, `away`, `mobile`, `online`).
- Status sticks between launches, and a live indicator confirms you're actually hidden.
- Close and reopen Scout without breaking the offline session, friends list or matchmaking controls — the windowless relay stays active until Riot and VALORANT close.

### 🎯 Crosshair library
**209 pro & community crosshairs** with pixel-accurate previews, nine selectable game scenes, movement/firing states, search, filters, favorites, comparison, and a full import-code builder. One click copies a code or share link, and community creations can be submitted for owner review.

### 🗺️ Interactive lineup lab
Browse attributed YouTube lineup guides on tactical maps with attack/defense, agent and ability filters. Scout shows where to stand and where utility lands, jumps to the saved video timestamp, keeps a private browser playbook, and accepts community submissions through a moderated map-marker flow.

### 🖱️ Pro sensitivity lab
A searchable database of **647 VALORANT player sensitivities** with an eDPI percentile, closest-pro matcher, cm/360 calculation, sensitivity distribution, and physical-distance conversion between eight popular shooters.

### 💰 Collection value
Your owned skins valued by content tier, plus your wallet (VP / RP / KC). Works straight from the lobby — no match required — and your own collection also shows inside the profile modal.

### 📈 Rank & RR history
Durable RR/rank history that survives past a single session, a **trends** panel, and a **tilt detector** that flags rough runs.

### 🕵️ Smurf radar
Heuristic flags that combine **account level vs. peak rank**, **K/D**, and **win-rate** to surface likely smurfs — with the reasons shown on hover.

### 👤 Deep player profiles
Click any player for a full drill-in:
- **Recent form** — K/D, win%, HS%, K/D/A averages.
- **Full weapon skin inventory** with real skin art (Standard guns show the base weapon render).
- **Past games** — agent, map, result, K/D/A, ACS, HS% — click into any match for the full scoreboard.
- **Encounters** — how many times you've queued **with or against** this player across sessions.
- One-click **tracker.gg** deep link.

### 🔓 Hidden-name handling
Resolves Incognito ("hidden") names where the client allows it, and never renders a bare `#` — unknowns fall back to a clean `Player-XXXX` tag.

### ⚡ Instalock & agent-select tools
- **Auto-instalock** that loops until your agent is locked (or you hit stop), with **per-map agent presets**.
- **Check side** (attack/defend) and **dodge** buttons.
- **Region selector** (NA / EU / AP / KR / LATAM / BR) with auto-detect.
- **Dry-run by default** — you explicitly opt in before anything touches the client.

### 🗂️ Encounter log
A local JSON ledger of everyone you've played with or against, with play counts and their latest stats — so "haven't I seen this Jett before?" finally has an answer.

### 🎮 Discord Rich Presence
Shows your VALORANT status on your Discord profile: **map, mode, rank, agent, side and live score** across lobby / agent-select / in-game.

### ⌨️ Terminal CLI
A fast, colour-coded `rich` scoreboard for a second monitor — same data, no browser.

### 🖌️ VALORANT ASCII studio
- A searchable **gallery** of chat-ready ASCII art across categories (Animals, Cute, Emojis, Funny, Texts, …).
- A **creator** with a text→banner generator, paintable draw grid, full-screen focus canvas, paste-safe style picker, favorites, copy trends, and moderated community publishing.
- Output is encoded the way VALORANT chat actually needs it (visible background fill, fixed-width rows, single-space joins) so the art survives the paste.

### 🎨 Built to look good
Cinematic dark UI, Framer-Motion animation, big readable type, agent splash art, and a reduced-motion-friendly fallback.

---

### Developers / manual run
```bash
pip install -r backend/requirements.txt
python run.py            # backend + terminal scoreboard, against the hosted dashboard
python run.py --no-cli   # backend only (no terminal window)
python run.py --cli      # terminal scoreboard only
```
---

## 🖼️ Screens

### scoreboard
![VALORANT live scoreboard showing ranks, RR, K/D, win rate, and party detection]
(docs/screenshots/screen.png)

### Player profile
![VALORANT player profile with match history, stats, and skin inventory]
(docs/screenshots/profile.png)

### ASCII chat-art studio — gallery & creator
![VALORANT ASCII chat-art studio gallery](docs/screenshots/ascii-gallery.png)
![ASCII creator](docs/screenshots/ascii-creator.png)

### Terminal CLI
![Terminal scoreboard](docs/screenshots/cli.svg)

### Discord Rich Presence
![Discord presence](docs/screenshots/discord.png)

---

## ⌨️ Terminal CLI

```bash
python cli.py                 # live table, refreshes every 5s
python cli.py --once          # print once and exit
python cli.py --interval 3    # custom refresh seconds
python cli.py --seed 12       # pick a demo lobby
```

Columns: Party · Agent · Name · Rank · RR · Peak (with act) · Previous · Leaderboard · HS% · Win-rate · K/D · Level.

---

## 🎮 Discord Rich Presence

Enabled by default — just have the **Discord desktop app** running. It updates every ~15s with your map, mode, rank, agent, side and live score. Disable it with `DISCORD_RPC=false` in your `.env`.

---

## ⚙️ Configuration

Copy `backend/.env.example` to `backend/.env`. **Everything is optional** — the app runs in demo mode with nothing set, and when VALORANT is open your PUUID is detected automatically from the running client (no need to enter it).

| Key | What it does |
|-----|--------------|
| `RIOT_API_KEY` | Optional official Riot API key (improves name resolution). |
| `RIOT_REGION` | Pin your region (`na`, `eu`, `ap`, `kr`, `latam`, `br`) instead of auto-detect. |
| `DATA_SOURCE` | `auto` (live if the client is running, else demo), `live`, or `demo`. |
| `DISCORD_RPC` | `true` / `false` — toggle Discord Rich Presence. |
| `ALLOW_LIVE_INSTALOCK` | `true` / `false` — allow real (non-dry-run) instalock/dodge. |

---

## 📜 License

Licensed under the **GNU General Public License v3.0** — see [`LICENSE`](LICENSE). © 2026 kryotrades.