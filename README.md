# Product-photo prompt formula: 70% frame, 30° angle, 85mm f/8, 45° softbox — swap 3 slots

[![make.fun · u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![make.fun rank](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/bmbngn/makefun-product-photo-formula/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![make.fun reward](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/bmbngn/makefun-product-photo-formula/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)

One reusable fill-in prompt formula plus one filled example, written
by `main.py` to `/output/entry.txt`. Only three bracketed slots change
per product — `[PRODUCT]`, `[SURFACE]`, `[BG COLOR]` — while every
photographic decision stays locked as a number: product fills 70% of
the frame, three-quarter view at 30°, 85mm lens at f/8, key softbox
45° left, white fill card right, rim light behind, soft contact
shadow, and a four-item negative list (no hands/props/text/watermark).

The filled example is the hard exposure case — a matte black ceramic
pour-over dripper on pale oak against a warm-white sweep — so the rim
light and fill card prove they earn their place, and "crisp glaze
detail" stands in for the template's "crisp label text" because a
dripper has no label.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

No dependencies beyond the Python 3 standard library. The program
asserts the gate (UTF-8, 1–780 characters, under 120 words, not only
whitespace) before writing, so a bad edit fails loudly instead of
producing an invalid entry.

## Design

- **Numbers, not adjectives:** "fills 70% of frame" survives
  marketplace thumbnail crops; "close-up" means whatever the image
  tool feels like. f/8 over fashionable f/1.8, because a blurred
  label is the commonest small-product listing failure.
- **A rig a seller can rebuild:** window or softbox at 45°, a foam
  board as fill, a desk lamp as rim — the formula doubles as a
  shooting recipe, not only a prompt.
- **One shop, one look:** the closing instruction ("swap only the
  bracketed slots; keep every number") stops per-product retuning
  from fragmenting a catalogue's visual identity.
- **Rejected defaults:** "studio lighting, white background, high
  quality" (every decision left to the tool), lifestyle hands-and-
  props scenes, top-down flat-lay (hides height and label), and the
  scented-candle example whose flame fights the locked lighting.

## License

MIT — see [LICENSE](LICENSE).
