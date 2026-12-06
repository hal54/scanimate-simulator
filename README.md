# Scanimate Simulator

A browser-based simulator of a [Scanimate](http://www.scanimate.com) — the analog animation computer used from the 1970s through the '80s to produce broadcast motion graphics in real time. It's built as a single self-contained web page styled like a Moog-style modular patch bay, not a historical replica: the analog behavior is modeled, not measured.

**[Open the live simulator](#)** — add this once GitHub Pages is enabled (see below).

## What it simulates

The signal path follows the machine described by Dave Sieg at scanimate.com:

1. **Artwork / Camera 1** — text, a shape, or an image on a simulated light table
2. **Raster & deflection** — an analog computer bends the CRT's scan to warp, move, and resize the image, driven by patch cables from oscillators, ramps, offsets, and math modules
3. **Rescan monitor / Camera 2** — a second camera re-scans the CRT, with lag, glow, noise, and scan lines
4. **Colorizer** — grey levels from the rescan camera are sliced into up to five colors

## Using it

- Drag from a copper (output) jack to an ivory (input) jack to patch a cable. Pick a cable up by its input end and drop it on empty space to unplug it.
- Drag a knob up/down to change it; double-click resets it; wheel and arrow keys work too; hold Shift for fine adjustment.
- Load one of the built-in demo patches (Fly-in, Ripple, Spin & zoom, Sections, Bass pump, Shear, Orbit, Blank) as a starting point, then repatch it.
- The Mouth Circuit can react to a synthetic beat, your microphone, or an audio file you load.

## Running it locally

It's a single HTML file with no build step and no dependencies beyond Google Fonts.

```bash
git clone https://github.com/hal54/scanimate-simulator.git
cd scanimate-simulator
open index.html   # or just double-click it, or serve it: python3 -m http.server
```

Microphone input requires either `https://` (as served by GitHub Pages) or `localhost` — browsers block mic access on a plain `file://` page.

## Publishing with GitHub Pages

This repo is set up to serve directly from the root of `main`. To turn that on:

1. Go to **Settings → Pages**
2. Under **Build and deployment → Source**, choose **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)` → **Save**

GitHub will publish it at `https://hal54.github.io/scanimate-simulator/` within a minute or two.

## Credit

Modeled after the real Scanimate signal flow documented at [scanimate.com](http://www.scanimate.com), maintained by Dave Sieg, one of the system's original 1980s operators. This project isn't affiliated with Scanimate, Computer Image, or Dave Sieg — it's a study aid inspired by that history.

## License

MIT — see [LICENSE](LICENSE).
