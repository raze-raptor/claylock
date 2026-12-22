# Claylock

**Check a 3D model’s shape before investing in materials.**

Supply a reference and a neutral render from a matched camera. Claylock checks silhouettes, proportions and functional clearances, then identifies what needs another view.

[Instructions](SKILL.md) · [Practical guide](GUIDE.md) · [Lantern review](examples/review.md)

## Install

```sh
npx skills add raze-raptor/claylock
```

Alternatively, copy the entire repository into the agent’s skills directory as `claylock`. Keep the guide and examples beside `SKILL.md`.

## Example prompts

> Compare a game prop with concept art at player distance. Recheck the outline after export.

> Review a product viewer against technical drawings. Preserve mounting points and flag unknown depth.

## Local exercise

The optional Python 3 tool requires Pillow. Supply equal-sized white-on-black masks and an unused output filename. Coral marks missing area and cyan marks excess. Add `--alpha` for transparent cutouts. Overlap alone cannot establish fit.

From the repository root run

```sh
python scripts/compare.py reference.png model.png difference.png
```

## Reuse

[Zlib licence](LICENSE). Commercial use and redistribution are allowed. Keep the notice, mark modified sources and credit the original authors accurately.
