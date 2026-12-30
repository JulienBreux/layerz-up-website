# Layerz Up specification

This document describes what the site does, the decisions behind it and the rules to follow when changing it. It matches version 1. **When a rule or a badge changes, update this file in the same pull request.**

## 1. Purpose

Layerz Up is a small retro game for makers. Every "first" in 3D printing earns a badge. For each badge, the site shows the steps to get there first, then its description.

- **Audience:** everyone, from the first Benchy to a self-designed model, whatever the printer brand.
- **Target cost:** €0, apart from the domain name.
- **Tone:** friendly and informal, short sentences, light humour, accurate technical advice. The French text uses "tu".

## 2. Decisions

| Topic | Decision | Reason |
|---|---|---|
| Name | Layerz Up | A pun on "level up" and "layer". Intended domain: `layerzup.com` |
| Accounts | None in version 1 | No server to pay for, no personal data to manage |
| Saved games | In the browser, with file export and import | Follows from having no accounts |
| Hosting | GitHub Pages, deployed from `main` by the `deploy.yml` GitHub Action | Free, with code and site in one place |
| Stack | Plain HTML, CSS and JavaScript, no build step | Easy to read, change and publish |
| Fonts | Served by the site | Visitors never go through a third party |
| Site languages | English, French, Brazilian Portuguese | Reach more makers |
| Documentation language | English only | One language for every document in the repository |

## 3. The game

### Earning a badge

- **Badges with steps:** earned when every step is ticked. An "Already done, tick all" button grants the badge at once.
- **Trophies:** earned automatically when the counter of successful prints reaches 1, 10 or 100. If the counter drops below the threshold, the trophy is removed.
- **Secret badges:** only a clue is visible. The name, drawing and description appear once the badge is earned.
- The date earned is saved. An earned badge can be undone, except a trophy.

### Points, levels and ranks

| Difficulty | Points | Outline | Number of badges |
|---|---|---|---|
| Easy | 100 XP | Bronze | 10 |
| Medium | 200 XP | Silver | 16 |
| Tough | 400 XP | Gold | 7 |

- The maximum total is 7,000 XP.
- One level every 500 XP, starting at level 1.
- There are 8 ranks, spread evenly over the maximum total: Apprentice, Tinkerer, Operator, Maker, Craftsman, Expert, Layer master, Legend. Adding badges raises that total, so it shifts the ranks.

### The screen

1. **Header:** language menu in the top right corner, level with the title (codes only on narrow screens), level and XP, button to the next badge, pixel printer. The printer prints the current badge layer by layer, following the ticked steps. Clouds drift slowly behind the scene, and stay still when the system asks for reduced motion.
2. **Toolbar:** filters (all, to earn, earned) and print counter.
3. **Worlds:** one colour band per world, with its grid of badges.
4. **Badge sheet:** drawing, difficulty, equipment needed, steps, description.
5. **Footer:** export, import, sound, reset, copyright with a GitHub link.

**Easter egg:** each click on the spool in the header heats it, from green to yellow, orange, red, then black. On the fourth click it explodes and the print turns into spaghetti for five seconds. A spool left alone for four seconds cools down. Typing "spaghetti" on the keyboard triggers the explosion directly. It earns no badge. Do not confuse it with the secret badge `toc`, which takes ten clicks on the rest of the scene.

Earning a badge triggers confetti and an 8-bit sound, which can be turned off.

## 4. The 33 badges

**World 1: first steps** (`debuts`)

| Id | Badge | Difficulty | Condition |
|---|---|---|---|
| `benchy` | First print | Easy | 5 steps |
| `filament` | First filament change | Easy | 4 steps |
| `couche` | First perfect first layer | Easy | 4 steps |
| `spaghetti` | First failure | Easy | 4 steps |
| `supports` | First supports | Easy | 4 steps |
| `lissage` | First ironing | Medium | 4 steps |
| `buse` | First 0.2 or 0.8 nozzle | Medium | 5 steps |
| `bouchon` | First unclogged nozzle | Medium | 5 steps |

**World 2: materials** (`matieres`)

| Id | Badge | Difficulty | Condition |
|---|---|---|---|
| `multi` | First multicolour print | Medium | 4 steps |
| `petg` | First PETG | Medium | 4 steps |
| `tpu` | First TPU | Medium | 5 steps |
| `technique` | First engineering filament | Tough | 5 steps |
| `sec` | First dried filament | Easy | 4 steps |
| `lumiere` | First print that glows | Medium | 4 steps |
| `kilo` | First kilo used | Medium | 4 steps |

**World 3: technique** (`technique-w`)

| Id | Badge | Difficulty | Condition |
|---|---|---|---|
| `inserts` | First inserts | Tough | 5 steps |
| `marathon` | First print over 24 h | Medium | 5 steps |
| `articule` | First articulated print | Easy | 4 steps |
| `filetage` | First printed thread | Medium | 4 steps |
| `aimant` | First hidden magnet | Tough | 5 steps |
| `bibuse` | First dual-nozzle print | Medium | 4 steps (dual nozzle) |
| `interface` | First supports in another material | Tough | 4 steps (several materials) |
| `debit` | First flow calibration | Medium | 4 steps |

**World 4: creation** (`creation`)

| Id | Badge | Difficulty | Condition |
|---|---|---|---|
| `modele` | First model of your own | Tough | 4 steps |
| `partage` | First shared model | Medium | 4 steps |
| `reparation` | First repair | Medium | 4 steps |
| `cadeau` | First printed gift | Easy | 4 steps |

**The counter** (`compteur`)

| Id | Badge | Difficulty | Condition |
|---|---|---|---|
| `bronze` | Bronze trophy | Easy | 1 on the counter |
| `argent` | Silver trophy | Medium | 10 on the counter |
| `or` | Gold trophy | Tough | 100 on the counter |

**Secrets** (`secrets`)

| Id | Badge | Difficulty | Condition |
|---|---|---|---|
| `zero` | To the last gram | Tough | “I did it” button |
| `miroir` | Full circle | Medium | “I did it” button |
| `toc` | Knock knock | Easy | 10 clicks on the printer |

## 5. Style

- **Mood:** 8-bit video game, bold flat colours, thick ink outlines (`#24163c`), no gradients.
- **One palette:** no dark theme.
- **Fonts:** Press Start 2P for titles, Atkinson Hyperlegible for text.
- **Drawings:** 16 × 16 pixel sprites written in code, with no image files.
- **Accessibility:** everything in the game works from the keyboard, focus is visible, and animations stop when the system asks for reduced motion.
- **Mobile:** no sideways scrolling from 360 px wide.

## 6. Technical notes

Everything is in `index.html`. The script contains:

| Name | Content |
|---|---|
| `PAL` | Sprite colours, one letter per colour |
| `W` | Worlds and their badges, with the French text |
| `TR` | Badges and worlds in English (`en`) and Brazilian Portuguese (`pt`) |
| `U` | Interface text in the three languages |

### A badge in `W`

| Field | Role |
|---|---|
| `id` | Identifier, unique and permanent |
| `l` | Difficulty: 1, 2 or 3 |
| `t`, `d` | Title and description |
| `s` | List of steps |
| `p` | The sprite |
| `k` | Optional: equipment needed (`dual` or `mats`) |
| `c` | Trophies: counter threshold |
| `x` | Secret badges: the clue |
| `auto` | Secret badge triggered by the site, with no button |

A sprite is a list of `colour x y width height` blocks on a 16 × 16 grid, in base 36 (`a` is 10, `g` is 16). For example, `r1ae2` draws a red rectangle at x = 1, y = 10, 14 wide and 2 high.

### Saved games

There are two `localStorage` keys:

- `layerup.lang`: the chosen language (`en`, `fr` or `pt`).
- `layerup.v1`: the game, in the same format as the exported file.

```json
{
  "v": 1,
  "steps": { "benchy": [0, 1] },
  "done": { "couche": "2026-12-30" },
  "prints": 3,
  "last": "benchy",
  "snd": true
}
```

`steps` holds the positions of the ticked steps, `done` the date earned, `prints` the counter, `last` the last badge touched and `snd` the sound setting. An imported file is checked before use: unknown badges and steps are ignored.

The keys start with `layerup`, the project's former name. This is intentional.

### Language selection

The site uses the saved choice, otherwise the first browser language it supports, otherwise English.

## 7. Rules not to break

1. **Never rename an `id` or a storage key.** Players would lose their badges.
2. **Do not reorder or insert steps** in an existing badge: saved games store their position. Adding a step at the end is fine.
3. **Translate every site text into all three languages**, with the same number of steps.
4. **Write all documentation in English**, including code comments, commits and pull requests.
5. **Call no third-party service**, whether fonts, scripts or analytics, without deciding on it first.
6. **Put nothing private in the repository:** it is public.

### Adding a badge

1. Add it to the right world in `W`, with a new `id` and its sprite.
2. Add its text to `TR.en.b` and `TR.pt.b`.
3. Update the tables in sections 3 and 4 of this document.
4. Go through the checklist below.

### Before publishing

- [ ] The page opens with no console errors.
- [ ] All three languages display, with no missing text.
- [ ] Ticking every step earns the badge, and it is still there after a reload.
- [ ] Exporting, resetting and importing brings back the same game.
- [ ] Nothing overflows at 360 px wide.

Merging into `main` runs `.github/workflows/deploy.yml`, which updates the public site. The workflow can also be started by hand from the Actions tab. When GitHub's own runners are stuck, start it with `self-hosted` and a temporary runner registered with `--ephemeral`, which takes one job and then removes itself. Never leave a self-hosted runner connected: the repository is public. It only publishes `index.html` and `fonts/`: add any new site file to its "Collect the site files" step. In the repository settings, the Pages source must be "GitHub Actions".

## 8. What's next

**To do**

- Check the live site.
- Register and connect `layerzup.com`, ideally before sharing the link: progress is tied to the site's address.
- Have a Brazilian maker proofread the Portuguese text.
- Choose a licence for the code. Without one, nobody has permission to reuse it.

**Ideas, not decided**

- Photos of real prints and a logo.
- More badges.
- A version 2 with accounts, sync between devices and shareable profiles, only if the site finds its audience. It would need a server and personal data management (GDPR).
