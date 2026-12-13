# Sharingan Within Words — Uchiha

![Mangekyō Sharingan — an interactive Uchiha eye artwork](banner.webp)

An interactive, dual-eye Canvas artwork built from words and phrases. The eyes blink, follow pointer movement, zoom, and pulse with chakra effects. Cycle through **17 selectable eye forms**, from the classic 1-Tomoe Sharingan to the 6-Tomoe Rinnegan, or let the eye evolve automatically.

<p align="center">
  <a href="sharingan_within_words_uchiha.html"><strong>▶ Open Sharingan Within Words</strong></a>
</p>

## At a glance

| | |
|---|---|
| Platform | Modern desktop or mobile browser |
| Built with | HTML, CSS, JavaScript and Canvas 2D |
| Dependencies | None. No build step and no external libraries. |
| Eye forms | 17 selectable forms across Sharingan, Mangekyō, Eternal Mangekyō and Rinnegan |
| Visual palettes | 5 treatments, including a dedicated Six Paths Rinnegan palette |
| Controls | Keyboard, pointer movement and on-screen buttons |

## Selected screenshots

A small selection of browser captures, showing three distinct designs from the 17 available forms. Captured in headless Chromium at 1280 × 800.

### 6-Tomoe Rinnegan

![Six-Tomoe Rinnegan with concentric rings and tomoe](docs/screenshots/rinnegan-six-tomoe.jpg)

### Itachi Mangekyō

![Itachi Mangekyō form](docs/screenshots/itachi-mangekyo.jpg)

### Sasuke Eternal

![Sasuke Eternal Mangekyō form](docs/screenshots/sasuke-eternal.jpg)

## Eye forms

| Family | Available forms |
|---|---|
| Classic Sharingan | 1-Tomoe, 2-Tomoe, 3-Tomoe |
| Mangekyō Sharingan | Indra, Madara, Izuna, Shisui, Itachi, Kamui, Fugaku, Sasuke, Shin and Sarada |
| Eternal Mangekyō | Madara Eternal, Sasuke Eternal |
| Rinnegan | Rinnegan, 6-Tomoe Rinnegan |

## Visual palettes

The artwork includes four standard Sharingan palettes and a dedicated Rinnegan treatment:

- **Uchiha Crimson** — Classic Sharingan
- **Tsukuyomi** — Blood Moon Genjutsu
- **Amaterasu** — Black Flame and Ember
- **Edo Tensei** — Reanimated Abyss
- **Rinnegan** — Six Paths Violet, applied automatically to both Rinnegan forms

## Controls

| Key | Action |
|---|---|
| M | Cycle to the next eye form |
| E | Toggle automatic evolution |
| Z | Toggle automatic zoom |
| S | Trigger a chakra spin surge |

Move the pointer to guide the gaze. Click or tap the artwork to trigger a chakra surge. The on-screen buttons provide the same four actions.

## How it works

The word field, sclera, iris, pupil, tomoe, rings and eyelid details are drawn onto Canvas layers. The animation loop composites those layers while updating blinking, gaze movement, zoom, iris rotation, morph transitions and chakra effects. Each eye form is drawn using its own geometry, while the Rinnegan forms use a dedicated violet palette.

## Run it

Open [`sharingan_within_words_uchiha.html`](sharingan_within_words_uchiha.html) in a modern browser, or serve the repository folder:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/sharingan_within_words_uchiha.html](http://localhost:8000/sharingan_within_words_uchiha.html).

## Project layout

| Path | What it contains |
|---|---|
| `sharingan_within_words_uchiha.html` | Complete standalone animation, 17 eye forms, palettes and controls |
| `banner.webp` | Mangekyō Sharingan repository banner |
| `docs/screenshots/` | Three selected browser captures |
| `.github/workflows/capture-screenshots.yml` | Reproducible Chromium screenshot capture for the three featured forms |

## Known limits

- Screenshots are captured in headless Chromium; other browsers have not been tested as part of this update.
- The artwork uses Canvas 2D and scales its internal render resolution for the display; sharpness and performance can vary by device.
- This repository currently has no license file.
