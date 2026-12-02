---
name: ogdynamic-slideshow
description: Create ogdynamic slideshows — animated GIFs that step through a canvas's variant designs, served at /g/{id} — through the ogdynamic MCP tools. Covers finding and provisioning slideshow template packages, designing the frame variants, the GIF URL and its params, frame/loop limits, and GIF design rules. Use when the user wants an animated or looping banner, GIF, rotating or multi-frame sequence, animated email header, or slideshow from canvas variants, mentions a /g/ URL or a template that ships slideshows, or needs frame timing, loop count, or GIF size fixed. Read the ogdynamic-canvas skill first for the document format, variants, and tool workflow.
---

# ogdynamic slideshow skill

A **slideshow** stitches a canvas's design family — the base design and its **variants** — into one animated GIF, served at `{OGDYNAMIC_URL}/g/{slideshowId}`. It is pure configuration: which design each frame paints, how long it stays on screen, how many times the GIF plays. The canvas is never touched by it. A frame is just a variant design, so everything in the `ogdynamic-canvas` skill applies here.

## What MCP can and cannot do

There are no slideshow tools. Through MCP you can **provision** a slideshow (create a canvas from a template that ships one), **design its frames** (they are ordinary variants), and **personalize** it by URL.

You cannot add a slideshow to an existing canvas, nor change a sequence's frames, order, timing, or loop count — that is the web editor's job, at `/canvases/{canvasId}/slideshows` on the host of the canvas's `edit_url` (`?slideshow={id}` opens one; the Studio offers the page on public canvases that have variants). When asked for those, set up the designs and hand back that link.

## Rules

| Constraint            | Limit                                                                                                    |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Frames per slideshow  | 2–10; array order is play order; a design may repeat                                                     |
| Frame delay           | 100–60,000 ms (a new frame starts at 1000); a GIF stores centiseconds, so values round up to a multiple of 10 |
| `loop_count`          | 0–99 — total plays: `0` loops forever, `1` plays once, `n` plays n times                                  |
| Name                  | ≤100 chars                                                                                               |
| Frame designs         | the base design or a variant of the same canvas; templates must show at least 2 different designs         |
| Size                  | the GIF is sized by the base canvas — every frame renders at that viewport, whatever size its variant was drawn at |
| Slideshows per template | ≤5                                                                                                     |

## The GIF URL

```text
https://cdn.ogdynamic.com/g/{slideshowId}                   // the animated GIF
https://cdn.ogdynamic.com/g/{slideshowId}?{fieldId}=value   // personalized — reaches every frame that declares the field
```

- **Public canvases only**: it serves while the canvas is `public` and 403s while `private`. Unlike `/c/{id}` there is no keyed door — `create_render` cannot publish a slideshow.
- **Always a GIF, hard cuts only** — no transitions, no other output format. `format`, `config[…]`, `_variant`, and `_key` are ignored on `/g/`: the designs come from the frames.
- **256 colors per frame**, each quantized on its own palette — flat shapes and type survive; photos and subtle gradients can band or dither.
- **Edits flow through on their own** — a frame's design, the sequence, the timing, and the loop count each version the GIF (`Cache-Control: public, max-age=10`, strong ETag). Nothing to re-render or re-mint.
- **Degrades, never breaks** — deleting a variant makes its frames paint the base design; deleting the canvas deletes its slideshows (`delete_canvas` asks for `confirm_variants`).

## Designing frames

- **One story across the frames** — hook, offer, call to action — with the chrome fixed (logo, brand line, palette, size) so only the message changes. The shipped templates hold three frames at 2.4–3.2 s each on an endless loop; as a rule of thumb 2.5–3.5 s per frame reads comfortably and under 1 s feels like a flicker.
- **First and last frames stand alone**: clients that don't animate GIFs (Outlook on Windows is the usual one) freeze on the first frame, and a finite loop ends on the last.
- **Same `fieldId`s wherever the meaning is the same** so one set of params personalizes the whole GIF. A param only reaches frames that declare it — `?headline=…` changes the frames carrying `headline` and leaves the others as designed, so check `get_canvas` → `override_fields` on every frame.
- **Every frame is a finished image**: guard dynamic copy with `lineClamp` + `textOverflow: "ellipsis"` as for any canvas — a GIF can't scroll, and overflowing text lands in every loop.
- **Design for 256 colors**: flat fills, bold type, few gradients; avoid thin light text on gradients. Prefer fewer, longer-held frames over many quick ones — bytes grow with frames × area (the shipped templates are 1200×500 and 1200×600).
- **`loop_count`**: `0` for evergreen banners; `1` (or a small `n`) when the animation is an introduction and the still image carries the message. Timing and loop can only be changed in the web editor, so a package's blueprint is what an MCP-created slideshow gets.

## Template packages

Slideshows ship inside templates as `extensions.slideshows`; `list_templates {type: "slideshows"}` lists the templates that carry them (e.g. `emailFlashSaleSlideshow`) and `create_canvas` — default `scope: "template"` — provisions each one. A blueprint names frames by variant slug (`null` is the base design):

```jsonc
"variants": [{ "slug": "offer", "name": "Offer", "file": "variants/offer.json" }, { "slug": "cta", "name": "CTA", "file": "variants/cta.json" }],
"extensions": { "slideshows": [{
    "name": "Flash sale loop", "loop_count": 0,
    "frames": [ { "variant": null,    "delay_ms": 2600 },
                { "variant": "offer", "delay_ms": 3000 },
                { "variant": "cta",   "delay_ms": 3200 } ] }] }
```

Every frame's design must share the base design's exact `width`×`height` (each GIF frame is one image). The blueprint shapes (`SlideshowBlueprint`, `SlideshowFrameBlueprint`) are in `ogdynamic-canvas/schema.json`.

## Workflow

1. `list_templates {type: "slideshows"}` — each row lists its designs (`variants`) and the canvas size.
2. `create_canvas {name, template}` — the whole package comes along; `extensions.slideshows[]` carries each GIF's `image_url`, `loop_count`, and `frames_count`. For one frame as a still image instead, use `scope: "design"` + `active_variant` (no slideshow is created).
3. Restyle the frames like any variants: `get_canvas {id: variantId}` → `update_canvas {id, items, updated_at}`. Variants restyle, never rewire — same node `id`s, `fieldId`s, and size on every frame.
4. Serve `image_url`, appending `?{fieldId}=value` params (percent-encoded).

## Example

```jsonc
list_templates { type: "slideshows" }
// → emailFlashSaleSlideshow (1200×500; variants offer, cta), …

create_canvas { name: "Spring sale", template: "emailFlashSaleSlideshow" }
// → { id: "01J…", image_url: "https://cdn.ogdynamic.com/c/01J…", edit_url: "{app}/canvases/01J…/edit",
//     variants: [{ id: "01K…", name: "Offer", slug: "offer",
//                  variant_url: "https://cdn.ogdynamic.com/c/01J…?_variant=offer&_updatedAt=…", edit_url }, …],
//     extensions: { slideshows: [{ id: "01M…", name: "Flash sale loop", loop_count: 0, frames_count: 3,
//                                  image_url: "https://cdn.ogdynamic.com/g/01M…" }] } }

get_canvas { id: "01J…" }                       // the hook frame: label, first_name, headline, teaser, brand
update_canvas { id: "01J…", updated_at: "…",    // restyle the hook — same fieldIds, same 1200×500
    items: [ /* … */ ] }

// https://cdn.ogdynamic.com/g/01M…                                              → as designed, looping forever
// https://cdn.ogdynamic.com/g/01M…?first_name=Ada&discount=30%25&code=SPRING30  → personalized
```

## Pre-flight QA

- Play the downloaded GIF in a browser — a static preview shows one frame only. Check frame count, order, each delay, and the loop.
- Personalize with a short and a long value per field; long values must clamp, never overflow their frame.
- Look at the first and the last frame as stills.
- A 403 means the canvas is `private`; a squashed frame means its variant was drawn at another size; a param that changes nothing means no frame declares that `fieldId`.
