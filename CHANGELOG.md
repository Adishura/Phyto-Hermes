<h1 align="center">Phyto Hermes · Changelog</h1>

<p align="center">
  <a href="#rc-ix">RC IX</a> ·
  <a href="#rc-viii">RC VIII</a> ·
  <a href="#rc-vii">RC VII</a> ·
  <a href="#rc-vi">RC VI</a> ·
  <a href="#rc-v">RC V</a> ·
  <a href="#rc-iv">RC IV</a> ·
  <a href="#rc-iii">RC III</a> ·
  <a href="#rc-ii">RC II</a> ·
  <a href="#rc-i">RC I</a>
</p>

---

## Release Summary

| Release | Title | Highlights |
|---|---|---|
| RC IX | Nectaries and Pollinator Visits | Five nectar glands; bee and hummingbird feed, move between anthers and pollinate the stigma |
| RC VIII | Smooth HD | Full resolution restored, smoother motion, solid panels, depth-blur switch |
| RC VII | Fertilisation | Pollen tube, ovule entry, gamete release, double fertilisation |
| RC VI | Credits and Dissection First | © credits card, rounded header, flower opens in dissection view |
| RC V | Bee, Hummingbird and MD3 Interface | Two animal pollinators, MD3 icon dock, loading screen, full view |
| RC IV | Water Pollination | Rain, splashes, run-off and pollen carried by a drop |
| RC III | Identity and Continuous Pistil | Name, logo, IBM Plex Sans, continuous style and ovary |
| RC II | Wind Pollination | Wind flag, gusts, dotted pollen paths to the stigma |
| RC I | Pollen Grain and Flower | Procedural photoreal flower, pollen grain and ovule |

---

## RC IX

*Nectaries and Pollinator Visits · December 2026*

**Added**
- Five cushion-shaped nectar glands between the petal claws, each with glistening nectar drops; Nectary added to the parts and labels.
- Hummingbird feeding visit: hovers above the flower, dips its bill into a gland, swallows (throat pumping, drop shrinking), moves to a second gland and anther, then touches the stigma.
- Honey bee feeding visit: lands on an anther, extends its proboscis into a gland, carries pollen to a second anther and gland, then to the stigma.
- Pollen transfer between anthers, shown with lighter grains from the second anther and live grain counts.
- Petals flutter where wings or the bee touch them.
- Nectary design references (*Citrus*, *Brassica*, *Ranunculus*, *Hibiscus*) in the © card.

**Fixed**
- Mode taps no longer ignored during camera moves.
- Labels no longer show through the bottom dock.
- Hummingbird fully in view at the nectar glands.

**Added (release polish)**
- Fully offline: Three.js and IBM Plex Sans embedded; opens with no internet.
- Screen kept awake while the simulation is open.
- © alone in the title bar; depth blur and full view moved to the bottom dock; depth blur off by default.
- Hummingbird model linked in the credits.

**Changed**
- Each pollinator has its own space and no longer overlaps flower parts.
- Camera turns to a side view at each gland; the two petals in front fade so the gland stays visible.

---

## RC VIII

*Smooth HD · December 2026*

**Changed**
- Full HD rendering restored (pixel ratio, anti-aliasing and shadow quality).
- Smoother motion: shader warm-up at load, smoothed time step, lighter shadow updates when idle.
- More responsive touch on all buttons.
- All panels are solid dark MD3 surfaces; blur removed from the whole interface.

**Added**
- Depth-blur switch; toggling it reloads the simulation from the loading screen.

---

## RC VII

*Fertilisation · December 2026*

**Added**
- Fertilisation mode, unlocked once pollen reaches the stigma.
- Pollen tube grows from the grain, down the style, and bends into the ovule.
- A window opens near the tube tip; two male gametes in Brownian motion enter the ovule.
- Double fertilisation: one gamete fuses with the egg (zygote model), the other with the polar nuclei (endosperm).
- Expandable stage card with a rotating round arrow.

---

## RC VI

*Credits and Dissection First · December 2026*

**Added**
- © button opening a black MD3 credits card listing every author and model.

**Changed**
- Tapping the flower opens it in dissection view with Cutaway, Explode and Labels; pollination starts only from the dock.
- Title bar rounded as an MD3 surface.
- Credits removed from under the subtitle.

---

## RC V

*Bee, Hummingbird and MD3 Interface · December 2026*

**Added**
- Honey bee and hummingbird pollination modes.
- MD3 round icons with a subtle glow for Cutaway, Explode, Labels, Pollen, Wind, Water, Bee and Bird.
- Selected mode icon shown beside the title.
- Loading screen and a distinct app logo.
- Full view: full screen with orientation fit.

**Changed**
- Thin dark strip behind the title and subtitle.

---

## RC IV

*Water Pollination · December 2026*

**Added**
- Rain mode with an MD3 rain icon: drops fall, hit the petals, splash and run off.
- A drop strikes an anther and carries pollen to the stigma.

**Changed**
- Flat rain animation replaced with 3D drops and splashes.
- New way of showing wind.

---

## RC III

*Identity and Continuous Pistil · December 2026*

**Added**
- Name Phyto Hermes with a minimalist breeze-style MD3 logo and soft violet glow.
- IBM Plex Sans throughout.

**Fixed**
- Style now runs continuously into the ovary.
- Explode separates the style and ovary into their own parts.

---

## RC II

*Wind Pollination · December 2026*

**Added**
- Opening scene on a zoomed pollen grain; Simulate Pollination moves to the flower.
- Wind flag fluttering in the corner.
- Pollen lands on the stigma along dotted paths.

**Changed**
- Photoreal pass on the flower with no stylised look.

---

## RC I

*Pollen Grain and Flower · December 2026*

**Added**
- Procedural flower with realistic textures and natural curves: sepals, petals, stamens and pistil.
- Photoreal pollen grain and anatropous ovule models.

---

<p align="center"><sub><a href="README.md">README</a> · GitHub · Codeberg | Hosted on Cloudflare</sub></p>
