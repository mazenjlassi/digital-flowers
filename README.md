# Digital Flowers That Never Wilt 🌸

![Digital flowers bouquet rendered from code](output/poster.png)

▶️ **[Watch it live](https://mazenjlassi.github.io/digital-flowers/)** · 📥 [MP4 (15 s, intro + loop)](output/digital_flowers.mp4) · 🔍 [Close-up still](output/closeup.png)

A procedurally generated bouquet that exists only as code — every lily petal,
rose, leaf, sheet of wrapping paper, ribbon and the morpho butterfly is
modelled in 3D and drawn out of glowing monospace text tokens:

| Element | Word it is made of |
| --- | --- |
| Lilies | `lily()`, `bloom{}lily()`, `ij`, `01` |
| Roses | `rose()`, `rose(){}` |
| Leaves | `leaf;`, `leaf()` |
| Wrapping paper | `wrap=`, `paper[]=` |
| Ribbon | `bow()`, `ribbon[]` |
| Butterfly | `fly()`, `morpho{}` |
| Dew drops | `@`, `o` |

The render is 1080×1920 (Instagram/TikTok Reel format), 30 fps. It opens with a
4-second intro where a stream of glowing dust (trailing the butterfly) flies in
and assembles into the bouquet while the lilies bloom, then loops an
11-second rotating showcase with close-up zooms.

Core renderer based on the [`lilybouquet.py` gist by DISHANT-coder16](https://gist.github.com/DISHANT-coder16/e056e4a56f5f08adbeaca32a88814a51),
a recreation of the viral digital-flowers reel by [@diamondart.dev](https://www.instagram.com/p/DhCXpo8tAAj/).
CLI, headless rendering and MP4 export added here.

## Quick start

A ready-to-use virtualenv is already in `.venv/` (Python 3.14, `numpy`, `pygame-ce`).
If you move the project elsewhere, recreate it with:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

(`ffmpeg` with `libx264` is required for `export` and is already installed.)

### 1. Render a still image

```bash
.venv/bin/python digital_flowers.py preview --time 8 --out output/poster.png
```

`--time` is seconds into the timeline:

- `0.5 – 3.9` → intro: dust flying in and assembling the bouquet
- `4.0 – 15.0` → the looping bouquet showcase (close-ups around `9 – 13s`)

### 2. Export the full video (intro + one loop = 15 s)

```bash
.venv/bin/python digital_flowers.py export --out output/digital_flowers.mp4
```

Takes about 45 s on this machine. Useful flags: `--start`, `--end`, `--fps 30`,
`--crf 18` (lower = higher quality), `--scale 0.5` (540×960 for quick tests).

### 3. Play it live in a window

```bash
.venv/bin/python digital_flowers.py play --scale 0.55
```

Press `Esc` or `Q` to quit. Plays the intro once, then loops the showcase.

## Customising

Command line flags (all subcommands):

| Flag | Effect |
| --- | --- |
| `--seed N` | Different bouquet arrangement (default `4`) |
| `--no-butterfly` | Hide the morpho butterfly (and its dust-trail intro) |
| `--username "name"` | Adds a name line to the bottom-left HUD |
| `--scale 0.5` | Output resolution multiplier (default `1.0` = 1080×1920) |

Things worth tweaking at the top of `digital_flowers.py`:

- `TOKENS` — the words each material is spelled with. Replace `rose()`,
  `lily()` etc. with your own text (keep groups short, 2–9 chars work best).
- Colour palettes (`LILY_*`, `ROSE_*`, `PAPER_*`, `MORPHO_*`, `DUST_COLOR`…)
- `LOOP_SECONDS`, `INTRO_SECONDS`, `CLOSEUP_TIMES`, `CLOSEUP_ZOOM` — timing and camera moves
- `ROSE_CREAM_RATIO`, `LILY_RINGS`, `LEAF_COUNT`, `BUTTERFLY_SPAN` — bouquet composition
- `USERNAME` — set directly to always show a name in the HUD

## Files

```
digital_flowers.py      complete self-contained program (renderer + CLI)
requirements.txt        numpy, pygame-ce
.venv/                  virtual environment with dependencies installed
output/digital_flowers.mp4   15 s, 1080×1920, 30 fps export (intro + loop)
output/poster.png       1080×1920 still frame (whole bouquet)
output/closeup.png      1080×1920 still frame (close-up)
```

## Credit

If you post this, credit the original creators:
- Concept/reel: [@diamondart.dev](https://www.instagram.com/p/DhCXpo8tAAj/)
- Base Python recreation: [DISHANT-coder16 on Gist](https://gist.github.com/DISHANT-coder16/e056e4a56f5f08adbeaca32a88814a51)
