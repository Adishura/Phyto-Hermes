[README.md](https://github.com/user-attachments/files/36083813/README.md)
<p align="center">
  <img src="assets/banner.png" alt="Phyto Hermes — Interactive Flower and Pollination Simulator" width="100%">
</p>

<h1 align="center">Phyto Hermes</h1>

<p align="center"><i>Interactive Flower and Pollination Simulator</i></p>

<p align="center"><b><a href="https://phyto-hermes.stark-kodex.workers.dev">Launch the Simulator</a></b></p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#stages">Stages</a> ·
  <a href="#gallery">Gallery</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#technology">Technology</a> ·
  <a href="#credits">Credits</a> ·
  <a href="#releases">Releases</a> ·
  <a href="#license">License</a>
</p>

---

## About

Phyto Hermes is a photoreal 3D simulation of a flower, its parts and how it is pollinated. It opens on a single pollen grain, moves to a flower that can be cut away, exploded and labelled, then follows pollen by wind, water, a honey bee and a hummingbird to the stigma, ending in double fertilisation inside the ovule.

Every flower part, the pollen grain and the ovule are modelled and textured procedurally. It is built for classroom smart panels as well as desktop, tablet and phone.

---

## Stages

**Chapters:** 1 · Pollen (01) · 2 · The Flower (02–03) · 3 · Pollination (04–07) · 4 · Fertilisation (08–09)

| Stage | What You See | Tap to Explore |
|---|---|---|
| 01 · Pollen Grain | A macro pollen grain: echinate (spiny), reticulate wall with three germ pores | Simulate Pollination |
| 02 · Flower Parts | Sepals, petals, stamens (anther and filament), pistil (stigma, style, ovary) and five nectar glands, with labels | Cutaway · Labels |
| 03 · Dissection | Exploded view separating each whorl; cutaway halves the ovary to show ovules | Explode · Cutaway |
| 04 · Anemophily | Gusts sway the flower; pollen leaves the anthers and drifts along dotted paths to the stigma | Wind |
| 05 · Ombrophily | Raindrops hit petals, splash and run off; a drop strikes an anther and carries pollen to the stigma | Rain |
| 06 · Entomophily | A honey bee lands on an anther, sips nectar with its proboscis, carries pollen to a second anther and gland, then to the stigma | Bee |
| 07 · Ornithophily | A hummingbird hovers, feeds from two nectar glands, picks up pollen on its forehead and touches the stigma; its wings brush the petals | Bird |
| 08 · Pollen Tube | The grain germinates; the tube grows down the style and bends into the ovule through the micropyle | Fertilisation |
| 09 · Double Fertilisation | The tube tip opens; two male gametes move with Brownian motion, one fuses with the egg (zygote), one with the polar nuclei (endosperm) | — |

**Concepts:** Flower Morphology · Androecium · Gynoecium · Nectaries · Pollen Morphology · Anemophily · Ombrophily · Entomophily · Ornithophily · Pollen Transfer · Pollen Tube · Double Fertilisation · Zygote · Endosperm

---

## Gallery

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/screenshots/stage-01.webp" alt="Pollen Grain" width="100%"><br><sub><b>01 · Pollen Grain</b></sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/stage-02.webp" alt="Flower Parts" width="100%"><br><sub><b>02 · Flower Parts</b></sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/stage-03.webp" alt="Dissection" width="100%"><br><sub><b>03 · Dissection</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="assets/screenshots/stage-04.webp" alt="Anemophily (Wind)" width="100%"><br><sub><b>04 · Anemophily (Wind)</b></sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/stage-05.webp" alt="Hydrophily (Water)" width="100%"><br><sub><b>05 · Ombrophily (Rain)</b></sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/stage-06.webp" alt="Entomophily (Bee)" width="100%"><br><sub><b>06 · Entomophily (Bee)</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="assets/screenshots/stage-07.webp" alt="Ornithophily (Bird)" width="100%"><br><sub><b>07 · Ornithophily (Bird)</b></sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/stage-08.webp" alt="Pollen Tube" width="100%"><br><sub><b>08 · Pollen Tube</b></sub></td>
    <td align="center" width="33%"><img src="assets/screenshots/stage-09.webp" alt="Double Fertilisation" width="100%"><br><sub><b>09 · Double Fertilisation</b></sub></td>
  </tr>
</table>

---

## Controls

| Control | Function |
|---|---|
| Simulate Pollination | From the pollen grain, opens the flower |
| Cutaway · Explode · Labels | Top row of the dock: halve the flower, separate its whorls, name each part |
| Wind · Water · Bee · Bird | Bottom row: start a pollination mode (its icon appears beside the title) |
| Fertilisation | Unlocks once pollen reaches the stigma; pollen tube and ovule stages |
| Info card | Round arrow, bottom right: expand or minimise the stage card |
| Drag · Pinch · Tap | Rotate, zoom, select a flower part |
| © | Beside the title: credits for concept, models, references, libraries and fonts |
| Depth blur | On or off; the simulation reloads from the loading screen |
| Full view | Enters full screen and fits the panel orientation |

---

## Technology

HTML · CSS · JavaScript · Three.js · WebGL · GLB models · Cloudflare

<details>
<summary><b>Project files</b></summary>

| File | Contents |
|---|---|
| `index.html` | The whole simulator: scenes, procedural flower, pollen grain and ovule, pollinators, fertilisation, UI, embedded compressed models, Three.js and fonts (works offline) |
| `assets/banner.png` | README banner |
| `assets/screenshots/` | One screenshot per stage (README gallery) |

</details>

<details>
<summary><b>Hosting</b></summary>

Upload `index.html` to any static host: Cloudflare Workers/Pages, GitHub Pages or Netlify. No build step and no CDN: Three.js, IBM Plex Sans and all models are embedded, so it runs fully offline, even opened directly from storage on the classroom panel.

</details>

---

## Credits

| Contributor | Role |
|---|---|
| Aditya Sai Prasad, M.Sc. Agri Entomology, ASRB NET | Concept and Science; flower model, pollen grain and ovule (AI-assisted development) |
| Claude Opus 5.5 | Code Development & Engineering |
| OpenAI Astra 6 | Image Generation |
| DeepSeek R1 | Logical review, Contradiction detection |
| Perplexity Sonar 2 | Scientific Literature retrieval |

<details>
<summary><b>3D models</b></summary>

| Asset | Model | Creator | Licence |
|---|---|---|---|
| Honey bee | [Honey Bee](https://sketchfab.com/3d-models/honey-bee-aaf957992c1142bb8e3ad52c457ab014) | Tony's Classics | CC BY 4.0 |
| Raindrop shape | [CC0 - Drops](https://skfb.ly/o6qEN) | plaggy | CC BY 4.0 |
| Rain splash | [Splash Rain Animation / Drops](https://sketchfab.com/3d-models/splash-rain-animation-drops-915655a2afff4b56acce7da9f997176f) | tkkjee | CC BY 4.0 |
| Pollen-tube tip | [Root Structure](https://sketchfab.com/3d-models/root-structure-c294d45510664ae790fba5767d03d9d2) | arloopa | CC BY 4.0 |
| Zygote | [Zygote](https://sketchfab.com/3d-models/zygote-cdf81a00a7ef47419580cf5ff7c1c335) | SourLobster5747 | CC BY 4.0 |
| Hummingbird | [A realistic colorful humming bird](https://sketchfab.com/3d-models/a-realistic-colorful-humming-bird-5a2bf797a667430a9052bc196f5d3b50) | See model page | As listed on Sketchfab |

Models are optimised and recompressed (meshopt, WebP) and embedded in `index.html`; the raindrop and splash keep their geometry with a new water material; only the first bounce of the splash is used; only the root tip is used, recoloured, for the pollen tube; the hummingbird is simplified, with the wing flap and bill length driven in code. Used under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). The GPL-3.0 licence covers the code, not these models.

</details>

<details>
<summary><b>Nectary design references</b></summary>

Floral nectary discs of *Citrus* and *Brassica*, petal-base nectaries of *Ranunculus* and calyx nectaries of *Hibiscus*, modelled procedurally for Phyto Hermes.

</details>

<details>
<summary><b>Libraries and fonts</b></summary>

| Component | Licence |
|---|---|
| Three.js 0.160 (embedded) | GPL-3.0 |
| IBM Plex Sans (embedded) | SIL OFL 1.1 |

</details>

---

## Releases

| Release | Title | Date |
|---|---|---|
| RC IX | Nectaries and Pollinator Visits | Dec 2026 |
| RC VIII | Smooth HD | Dec 2026 |
| RC VII | Fertilisation | Dec 2026 |
| RC VI | Credits and Dissection First | Dec 2026 |
| RC V | Bee, Hummingbird and MD3 Interface | Dec 2026 |
| RC IV | Water Pollination | Dec 2026 |
| RC III | Identity and Continuous Pistil | Dec 2026 |
| RC II | Wind Pollination | Dec 2026 |
| RC I | Pollen Grain and Flower | Dec 2026 |

Full notes in [CHANGELOG.md](CHANGELOG.md).

---

## License

Distributed under the GNU General Public License v3.0 (GPL-3.0).

<p align="center"><sub>GitHub · Codeberg | Hosted on Cloudflare</sub></p>
