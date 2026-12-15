# Prism Mo — Split the light.

A pocket optics lab. A white beam hits a glass prism and fans into a real rainbow — every ray traced live with Snell's law and Cauchy dispersion, so violet genuinely bends more than red. Drag the prism, spin it, tilt the beam until the light can't escape and reflects inside the glass: total internal reflection, the trick inside fibre-optic cables. Or upload your own picture — its silhouette becomes a piece of glass, and the shape itself decides how the light bends. No account, no server: your bench and your pictures never leave the browser.

**▶ Live demo: https://openx-mo.vercel.app/prism-mo/**

![Prism Mo: a heart-shaped piece of glass splitting a white beam into a spectrum](screenshot.png)

## Features

- **Real physics, hand-written tracer** — vector-form Snell's law at every surface, Cauchy dispersion `n(λ) = A + B/λ²` per glass, total internal reflection when the exit angle would exceed 90°. 25 wavelengths traced per beam, zero libraries.
- **Image glass** — upload a PNG / JPG / WebP (or drag & drop it onto the bench) and the picture becomes a glass solid: transparent pictures use their alpha silhouette, photos use their dark areas (invertible). Rays march through a coverage mask of the shape and refract at its boundary using the mask gradient as the surface normal — a heart, a letter and a face all bend light differently. *Coloured glass* mode also filters the beam through the picture's colours; *clear glass* keeps only the shape. Drag, spin and scale it like any other element. Processed locally, never uploaded.
- **Two viewpoints** — *Bench* looks down on the optics table; *Front screen* stands you in front of the screen, where the projected spectrum is auto-magnified (labelled ×N) with a wavelength ruler, spread bracket and live θ₁ / δ / n readouts. Same traced rays, same landings — drag in front view to tilt the beam and watch the spectrum slide. If the beam misses the screen, the front view says so instead of going dark.
- **Smooth dragging** — pointer moves are coalesced into animation frames; while you drag, the tracer drops to 13 wavelengths and skips glow passes, then returns to full 25-wavelength quality the moment you let go (readouts identical either way). Picture-glass ray marching strides through a precomputed distance field, and the bench backdrop is cached.
- **Drag everything** — prism, lens, mirrors, light source and screen all move; a round handle rotates the selected element. The spectrum, angles and readouts update as you drag.
- **Live readouts** — incidence θ₁, deviation δ at 550 nm, refractive index n, and the spectrum spread measured on the screen, plus a dispersion curve n(λ) for the selected glass.
- **Presets** — Rainbow, Heart glass (a built-in silhouette demo) and Trapped light (total internal reflection) free; Newton recombine (second prism folds the rainbow back to white), Lens focus and Periscope in Pro.
- **Glasses** — crown glass free; flint and diamond (n ≈ 2.42, rainbows with real width) in Pro, for prisms and picture glass alike.
- **Bench themes** — Midnight and Paper free; Blueprint, Ember and Violet lab in Pro.
- **Export** — PNG 1024 free; Pro adds PNG 2048, share links (the whole bench rides in the URL hash) and JSON save / load.
- **Bilingual** — English / 繁體中文 toggle, white / silver / black app themes.
- **Single file** — one `index.html`; works offline once loaded.

## How to use

1. Open the demo — the rainbow is already on the screen.
2. Drag the prism or its round handle; watch θ₁ and δ change.
3. Open the ☰ drawer for presets, beam angle, glass and readouts.
4. Try *Trapped light*, then tilt the beam slowly until the ray escapes.
5. Tap *Front screen* under the bench to see the spectrum head-on, big and clear; drag sideways to tilt the beam.
6. Open the drawer and upload your own picture — watch its silhouette split the beam; toggle clear / coloured glass and invert the shape.
7. Export a PNG when it looks right (exports the view you're looking at).

## Free vs Pro

- **Free:** white beam, crown-glass prism, one uploaded picture as glass (160 px silhouette mask, clear + coloured modes), screen spectrum with wavelength ruler, Bench + Front screen viewpoints, live angle readouts, dispersion curve, Rainbow + Heart glass + Trapped light presets, Midnight + Paper benches, PNG 1024 export.
- **Pro (MGL Pro):** flint + diamond glass (prisms and pictures), several pictures on the bench at once with finer 256 px masks, laser colours with a wavelength dial, extra prisms / lens / mirrors, parallel beams, Newton + Lens + Periscope presets, extra bench themes, PNG 2048, share links, JSON save / load.

## Honest model

Angles are real; the bench is a teaching model. Glass indices use published Cauchy coefficients, the lens is an ellipse boundary, picture glass refracts at a smoothed silhouette mask (surface normals from the mask gradient), and brightness/Fresnel losses are not simulated. Uploaded pictures are processed in your browser only and are not stored in share links or JSON. Not a laser safety device.

## Support

These open-source Mo projects are built in the open and free to use.
If one of them saved you time or made you smile, you can support the next build:

**[Buy Me a Coffee — @whynotartmoney](https://buymeacoffee.com/whynotartmoney)**

Support is optional and never gates any feature — every project stays MIT-licensed and fully offline.
