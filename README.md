# 🦖 Dino World 🦕

A playful dinosaur world for little explorers (ages 2–5). Built as a single
static page — no build step, no dependencies, works offline.

## What kids can do

- **Hatch dinos** — tap "Hatch a Dino", pick an egg (8 species: T-Rex,
  Triceratops, Stegosaurus, Brontosaurus, Pterodactyl, Ankylosaurus,
  Velociraptor, Parasaurolophus), then tap the egg 3 times to hatch it.
- **Land & sky** — Pterodactyls fly in the sky, everyone else walks the land.
- **Tap to hear them** — every dino roars (Web Audio) and talks (speech
  synthesis) when tapped, with a name tag above it.
- **Learn about them** — each dino has a blue ❓ chip (or long-press it) that
  opens a side panel explaining what the dinosaur is, what it does, and what
  it eats. There's a "Read to me" button for kids who can't read yet.
- **Feed them** — pick a food (🍖 meat, 🥬 leaves, 🍎 fruit, 🐟 fish, 🥚 egg)
  from the bottom tray and tap a dino. Right food = hearts + happiness;
  wrong food = a funny "Yuck!".
- **Lifecycle** — hunger drops slowly over time. Feed a dino 5 times and it
  grows BIG. If hunger hits zero, the dino flies away to dino heaven 🕊️
  (kid-friendly version of starving/dying).

## Run locally

Just open `index.html` in a browser, or:

```bash
npx serve .
# or
python -m http.server
```

## Deploy

Any static host works. On Vercel:

```bash
npx vercel --prod
```

## Files

- `index.html` — the whole app (HTML + CSS + JS)

## Tech notes

- Zero dependencies, single file.
- Sounds are synthesized with the Web Audio API (no audio files).
- Speech via the browser's built-in `speechSynthesis`.
- Touch-friendly: big buttons, no drag precision needed, works on phones/tablets.
