# Sharingan Within Words — Uchiha

![Sharingan Within Words — an interactive Uchiha eye artwork](banner.webp)

An interactive Canvas artwork in which the eyes, iris, pupil and surrounding atmosphere are constructed from words and phrases. The eyes blink, follow pointer movement, zoom and pulse with crimson chakra effects. Switch between Sharingan and Mangekyō forms, change palettes, or generate a fresh word arrangement.

<p align="center">
  <a href="sharingan_within_words_uchiha.html"><strong>▶ Open Sharingan Within Words</strong></a>
</p>

## At a glance

| | |
|---|---|
| Platform | A modern desktop or mobile browser |
| Built with | Plain HTML, CSS, JavaScript and Canvas 2D |
| Dependencies | None. No build step and no external libraries. |
| Eye forms | 6 forms: 1-Tomoe, 2-Tomoe, 3-Tomoe, Itachi Mangekyō, Sasuke Eternal and Kamui Mangekyō |
| Palettes | 4 palettes: Uchiha Crimson, Tsukuyomi, Amaterasu and Edo Tensei |
| Controls | Keyboard, pointer movement and on-screen buttons |

## Screenshots

Real captures taken on 13 December 2026 in headless Google Chrome at 1280 × 800. Auto zoom was switched off (`Z`) for the screenshots so the full composition remains in frame. The page ran without browser JavaScript errors.

### Classic 3-Tomoe Sharingan

![Classic 3-Tomoe Sharingan eyes with the word-built background](docs/screenshots/sharingan-classic.jpg)

### Mangekyō forms

| Itachi Mangekyō | Sasuke Eternal |
|---|---|
| ![Itachi Mangekyō form](docs/screenshots/sharingan-mangekyo.jpg) | ![Sasuke Eternal form](docs/screenshots/sharingan-sasuke.jpg) |

| Kamui Mangekyō | Tsukuyomi palette |
|---|---|
| ![Kamui Mangekyō form](docs/screenshots/sharingan-kamui.jpg) | ![Sharingan using the Tsukuyomi palette](docs/screenshots/sharingan-tsukuyomi.jpg) |

### Help panel

![Sharingan animation with the keyboard help panel open](docs/screenshots/sharingan-help.jpg)

## Controls

| Key | Action |
|---|---|
| Space | Blink |
| B | Toggle automatic blinking |
| Z | Toggle automatic zoom |
| S | Trigger a chakra spin surge |
| M | Cycle the Sharingan form |
| C | Change the colour palette |
| R | Generate a new word arrangement |
| H | Show or hide the help panel |
| F | Toggle full screen |

The buttons along the bottom provide the same controls. Move the pointer across the canvas to move the gaze; click or tap the artwork to trigger a chakra surge.

## How it works

The word field, sclera, iris, pupil, tomoe and eyelid details are drawn onto Canvas layers. The animation loop composites those layers while updating blinking, gaze movement, zoom, iris rotation and chakra effects.

```mermaid
flowchart LR
  A["Word and phrase lists"] --> C["Build Canvas layers"]
  B["Palette and eye form"] --> C
  C --> D["Animation frame"]
  E["Keyboard, pointer and buttons"] --> D
  D --> F["Canvas artwork"]
```

## Run it

Open [`sharingan_within_words_uchiha.html`](sharingan_within_words_uchiha.html) in a modern browser, or serve the repository folder:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/sharingan_within_words_uchiha.html](http://localhost:8000/sharingan_within_words_uchiha.html).

## Project layout

| Path | What it contains |
|---|---|
| `sharingan_within_words_uchiha.html` | Complete standalone animation: Canvas drawing, word lists, forms, palettes and controls |
| `banner.webp` | Original full-resolution repository banner (2048 × 682) |
| `docs/screenshots/` | Browser captures of the classic eye, Mangekyō forms, palette and help panel |
| `.github/workflows/capture-screenshots.yml` | Reproducible headless-Chrome screenshot capture |

## Known limits

- Screenshots for this README were captured in headless Google Chrome; other browsers have not been tested here.
- The artwork uses Canvas 2D and adapts its canvas resolution to the display; visual sharpness and performance can vary by device.
- This repository currently has no license file.
