# Layerz Up

Retro 8-bit badges for every first in 3D printing. In English, French and Brazilian Portuguese.

A static site with no build step, no account and no tracking: progress stays in the visitor's browser.

## Run it locally

```sh
npx http-server .
```

## Edit it

Start with the [specification](SPEC.md) (in French): decisions, badges, data formats and rules.

Everything is in `index.html`:

- `W`: worlds, badges, steps and pixel sprites, with the French text
- `TR`: English and Brazilian Portuguese badge text
- `U`: interface text in the three languages

Keep existing badge ids and the order of their steps: saved games refer to them.

## Credits

© 2026 [JulienBreux](https://github.com/JulienBreux). Fonts: Press Start 2P and Atkinson Hyperlegible, with their licences in `fonts/`.
