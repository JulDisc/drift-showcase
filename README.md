# DRIFT — a LoRA explorer

**Travel through the latent space of a Flux model and its LoRA.**

DRIFT is a tool I am developing for my artistic practice, to explore what a fine-tuned image model can produce. Rather than adjusting settings and judging results in separate steps, the exploration happens *visually*: you pick an image, see its neighbours, move toward the ones that matter, and let the search drift.

![DRIFT — Compass](assets/drift-compass.png)

## Principles

- **Compass** — the current image at the centre, surrounded by variations along seed, guidance and LoRA scale. Each click moves the centre; an amplitude control sets the size of the step.
- **Drift** — an automatic walk through latent space: seeds are interpolated step by step so the image keeps morphing. Pause on any frame and branch from it.
- **Map** — every image is placed on a map of the journey and grouped into families, to see where the exploration has been and return to any point.
- **Gallery** — sessions, families, a selection of retained images, playback.
- **Full quality** — chosen images are upscaled without being regenerated, so what was selected stays exactly as it was.

Every image is reproducible: the chain of seeds and interpolations that produced it is stored with it.

![DRIFT — Gallery](assets/drift-gallery.png)

## Images

Made with DRIFT.

| | | |
|---|---|---|
| ![](assets/image-01.jpg) | ![](assets/image-02.jpg) | ![](assets/image-03.jpg) |

## Stack

Flux dev + a custom LoRA · ComfyUI (local GPU or rented H100) · SeedVR2 for upscaling · a small Python server and a single-page interface.

## Status

Work in progress. The code is private — available on request.

By **Julien Discrit**, visual artist, AI specialist, co-founder of generative studio DREMM
