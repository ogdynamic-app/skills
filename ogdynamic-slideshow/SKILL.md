---
name: ogdynamic-slideshow
description: Create and edit ogdynamic slideshows — animated GIFs that step through a canvas's variant designs, served at /g/{id} — through the ogdynamic MCP tools. Covers finding and provisioning slideshow template packages, creating and editing slideshows with the slideshow tools, designing the frame variants, the GIF URL and its params, frame/loop limits, and GIF design rules. Use when the user wants an animated or looping banner, GIF, rotating or multi-frame sequence, animated email header, or slideshow from canvas variants, asks to add a slideshow to a canvas or change a slideshow's frames, order, timing, or loop count, mentions a /g/ URL or a template that ships slideshows, or needs frame timing, loop count, or GIF size fixed. Read the ogdynamic-canvas skill first for the document format, variants, and tool workflow; slideshows can also be rule-set targets (see `ogdynamic-ruleset`).
---

# ogdynamic slideshow skill

A **slideshow** stitches a canvas's design family — the base design and its **variants** — into one animated GIF, served at `{OGDYNAMIC_URL}/g/{slideshowId}`. It is pure configuration: which design each frame paints, how long it stays on screen, how many times the GIF plays. The canvas is never touched by it. A frame is just a design, so everything in the `ogdynamic-canvas` skill applies here. A slideshow can also be a **rule set** target (`type: "slideshow"` on `/r/{id}` — see the `ogdynamic-ruleset` skill).

## The slideshow tools

Four tools on the canvas MCP server cover a slideshow's whole life (`list_images` lists slideshows too — `type: "slideshow"` filters globally, `canvasId` keeps it to one base canvas's slideshows):

| Tool               | Arguments                                                 | Result                                                                                                             |
| ------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `list_images`      | `canvasId` (base canvas), optional `type`, `limit`, `cursor` | `{images, next_cursor, has_more}` — rows `{id, type: "slideshow", name, canvas_id, loop_count, image_url, updated_at}`, newest first, 10 a page by default (max 200) |
| `create_slideshow` | `canvasId`, `name`, `loop_count`, `frames`                | `{id, canvas_id, name, loop_count, image_url, edit_url, frames, updated_at}`                                      |
| `update_slideshow` | `id`, `name`, `loop_count`, `frames`                      | the updated slideshow row in the same shape                                                                        |
| `delete_slideshow` | `id`                                                      | `{deleted: true, id}` — destructive                                                                                |

`create_slideshow` and `update_slideshow` return the full slideshow shape — `id`, `canvas_id`, `name`, `loop_count`, `image_url`, `edit_url`, `frames` in play order, and `updated_at` — while `list_images` rows are lighter and carry no `frames` or `edit_url`. A frame is `{"variant_id": "<variant ULID>", "delay_ms": 2800}`, or `{"delay_ms": 2800}` (`variant_id` omitted or `null`) for the base design.

- **`variant_id` is an id, not a slug.** Template blueprints name frames by variant slug (`"variant": "offer"`); the tools take the variant's ULID — `get_canvas` on the base → `variants[].id`, or the `create_canvas` response. The base canvas's own id is rejected there: omit `variant_id` for the base design.
- **`create_slideshow` needs a public base canvas** — a private one errors (publish first: `update_canvas {id, status: "public", updated_at}`), and a variant's id errors and names the base. `list_images` (`canvasId` must be the base canvas) and `update_slideshow` work regardless of the canvas's status.
- **Every frame's design must be a variant of that canvas**, or nothing is written — another canvas's variant is rejected even for the same user. A design may repeat.
- **`update_slideshow` replaces the whole sequence**, the way `update_canvas` replaces `items`: send the complete `frames` with `name` and `loop_count`. It takes no `updated_at` stamp, so there is no conflict detection — read the row with `list_images`, change it, send it back; a concurrent edit is last-write-wins.
- **The GIF URL never changes** across updates. `delete_slideshow` retires it; the canvas and its designs stay.

The web editor is still the place for drag-and-drop reordering and live playback: a create/update result's `edit_url` is `/canvases/{canvasId}/slideshows?slideshow={id}`, open only while the canvas is public.

## Rules

| Constraint            | Limit                                                                                                    |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Frames per slideshow  | 2–10; array order is play order; a design may repeat                                                     |
| Frame delay           | 100–60,000 ms, required on every frame (the web editor starts a new one at 1000); a GIF stores centiseconds, so values round up to a multiple of 10 |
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

- **Created on public canvases; no render-time privacy gate**: `create_slideshow` requires a public base canvas, but `/g/{id}` does not check canvas privacy when it renders — a slideshow on a canvas later made `private` still serves. Keep anything private out of a canvas with a slideshow. Unlike `/c/{id}` there is no keyed door — `create_render` cannot publish a slideshow.
- **Always a GIF, hard cuts only** — no transitions, no other output format. `format`, `config[…]`, `_variant`, and `_key` are ignored on `/g/`: the designs come from the frames.
- **256 colors per frame**, each quantized on its own palette — flat shapes and type survive; photos and subtle gradients can band or dither.
- **Edits flow through on their own** — a frame's design, the sequence, the timing, and the loop count each version the GIF (`Cache-Control: public, max-age=10`, strong ETag). Nothing to re-render or re-mint.
- **Degrades, never breaks** — deleting a variant makes its frames paint the base design; deleting the canvas deletes its slideshows (`delete_canvas` asks for `confirm_variants`).

## Designing frames

- **One story across the frames** — hook, offer, call to action — with the chrome fixed (logo, brand line, palette, size) so only the message changes. The shipped templates hold three frames at 2.4–3.2 s each on an endless loop; as a rule of thumb 2.5–3.5 s per frame reads comfortably and under 1 s feels like a flicker.
- **First and last frames stand alone**: clients that don't animate GIFs (Outlook on Windows is the usual one) freeze on the first frame, and a finite loop ends on the last.
- **Same `fieldId`s wherever the meaning is the same** so one set of params personalizes the whole GIF. A param only reaches frames that declare it — `?headline=…` changes the frames carrying `headline` and leaves the others as designed, so check `get_canvas` → `override_fields` on every frame.
- **Every frame is a finished image**: guard dynamic copy with `lineClamp` + `textOverflow: "ellipsis"` as for any canvas — a GIF can't scroll, and overflowing text lands in every loop.
- **Design for 256 colors**: flat fills, bold type, few gradients; colorful shape nodes are fine — one motif per node (see Shapes in the `ogdynamic-canvas` skill); avoid thin light text on gradients. Prefer fewer, longer-held frames over many quick ones — bytes grow with frames × area (the shipped templates are 1200×500 and 1200×600).
- **`loop_count`**: `0` for evergreen banners; `1` (or a small `n`) when the animation is an introduction and the still image carries the message. A template's blueprint is only the starting point — `update_slideshow` retimes, reorders, or re-loops it.

## Template packages

Slideshows ship inside templates as `extensions.slideshows`; `list_templates {type: "slideshows"}` lists the templates that carry them (e.g. `emailFlashSaleSlideshow`) and `create_canvas` — default `scope: "template"` — provisions each one as a row that `update_slideshow` can then change. A blueprint names frames by variant slug (`null` is the base design):

```jsonc
"variants": [{ "slug": "offer", "name": "Offer", "file": "variants/offer.json" }, { "slug": "cta", "name": "CTA", "file": "variants/cta.json" }],
"extensions": { "slideshows": [{
    "name": "Flash sale loop", "loop_count": 0,
    "frames": [ { "variant": null,    "delay_ms": 2600 },
                { "variant": "offer", "delay_ms": 3000 },
                { "variant": "cta",   "delay_ms": 3200 } ] }] }
```

Every frame's design must share the base design's exact `width`×`height` (each GIF frame is one image). The blueprint shapes (`SlideshowBlueprint`, `SlideshowFrameBlueprint`) are in `ogdynamic-canvas/schema.json`. For one design as a still image instead, use `scope: "design"` + `active_variant` — no slideshow is created.

## Workflow

1. **Get a slideshow** — either `list_templates {type: "slideshows"}` (each row lists its designs, `variants`, and the canvas size) → `create_canvas {name, template}`, which provisions the package's slideshow along with its designs; or `create_slideshow` on a public base canvas that already has the designs it needs.
2. **Restyle the frames** like any variants: `get_canvas {id: variantId, view: "full"}` → `update_canvas {id, items, updated_at}`. Variants restyle, never rewire — same node `id`s, `fieldId`s, and size on every frame.
3. **Set the sequence** — `list_images {canvasId}` → `update_slideshow {id, name, loop_count, frames}`, naming each frame's design by variant id.
4. **Serve** `image_url`, appending `?{fieldId}=value` params (percent-encoded).

## Example

```jsonc
list_templates { type: "slideshows" }
// → emailFlashSaleSlideshow (1200×500; variants offer, cta), …

create_canvas { name: "Spring sale", template: "emailFlashSaleSlideshow" }
// → { id: "01J…", image_url: "https://cdn.ogdynamic.com/c/01J…", edit_url: "{app}/canvases/01J…/edit",
//     variants: [{ id: "01K…", name: "Offer", slug: "offer",
//                  variant_url: "https://cdn.ogdynamic.com/c/01J…?_variant=offer&_updatedAt=…", edit_url },
//                { id: "01L…", name: "CTA", slug: "cta", … }],
//     extensions: { slideshows: [{ id: "01M…", name: "Flash sale loop", loop_count: 0, frames_count: 3,
//                                  image_url: "https://cdn.ogdynamic.com/g/01M…" }] } }

get_canvas { id: "01J…", view: "full" }          // the hook frame: label, first_name, headline, teaser, brand
update_canvas { id: "01J…", updated_at: "…",    // restyle the hook — same fieldIds, same 1200×500
    items: [ /* … */ ] }

// Hold the offer frame longer and show the CTA twice — same GIF URL
update_slideshow { id: "01M…", name: "Flash sale loop", loop_count: 0,
    frames: [ { delay_ms: 2600 },                      // base design: no variant_id
              { variant_id: "01K…", delay_ms: 4000 },  // offer
              { variant_id: "01L…", delay_ms: 3200 },  // cta
              { variant_id: "01L…", delay_ms: 3200 } ] }
list_images { canvasId: "01J…" }                // → { images: [{ id: "01M…", type: "slideshow", name: "Flash sale loop",
                                                //      canvas_id: "01J…", loop_count: 0,
                                                //      image_url: "https://cdn.ogdynamic.com/g/01M…", updated_at: "…" }],
                                                //     next_cursor: null, has_more: false }

// https://cdn.ogdynamic.com/g/01M…                                              → as designed, looping forever
// https://cdn.ogdynamic.com/g/01M…?first_name=Ada&discount=30%25&code=SPRING30  → personalized
```

A second sequence on a canvas that already has its designs:

```jsonc
get_canvas { id: "01J…" }                       // → variants: [{ id: "01K…", … }, { id: "01L…", … }]
create_slideshow { canvasId: "01J…", name: "Teaser", loop_count: 1,
    frames: [ { delay_ms: 1200 }, { variant_id: "01L…", delay_ms: 2600 } ] }
```

## Pre-flight QA

- Play the downloaded GIF in a browser — a static preview shows one frame only. Check frame count, order, each delay, and the loop.
- Personalize with a short and a long value per field; long values must clamp, never overflow their frame.
- Look at the first and the last frame as stills.
- If `create_slideshow` errors, the base canvas is likely `private` (publish it with `update_canvas`) or the id is a variant; a squashed frame means its variant was drawn at another size; a param that changes nothing means no frame declares that `fieldId`; the wrong design on a frame means its `variant_id` names the wrong variant — match ids against `get_canvas` → `variants`. Remember `/g/{id}` does not enforce canvas privacy, so do not rely on `status: "private"` to hide a slideshow.
