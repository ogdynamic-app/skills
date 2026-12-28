---
name: ogdynamic-canvas
description: Design ogdynamic canvases (OG/social images, banners, email headers) through the ogdynamic MCP tools — create from templates or template packages, edit the document JSON, add variant designs (alternate themes behind one image URL), override dynamic layers, publish renders. Use when creating, editing, or rendering ogdynamic canvases, canvas variants, OG images, or banners, or adding SVG shapes and decoration to them. Read before authoring a canvas items tree.
---

# ogdynamic canvas skill

A canvas is a background `Fill` plus a tree of nodes (`items`), rendered to png/webp/jpeg. Edit it via the ogdynamic MCP tools; the same JSON hydrates losslessly in the web editor. A canvas can carry **variants** — alternate designs served behind the same image URL — and a family of designs can be stitched into **slideshows** (animated GIFs; see the `ogdynamic-slideshow` skill). A canvas or variant can also be a **rule set** target — a different image per request behind `/r/{id}` (see the `ogdynamic-ruleset` skill).

Full documentation: [ogdynamic.com/docs](https://ogdynamic.com/docs) — browse it when you need more detail: [#canvases](https://ogdynamic.com/docs#canvases) (tool workflow), [#document-format](https://ogdynamic.com/docs#document-format), [#image-urls](https://ogdynamic.com/docs#image-urls) (URL params & overrides), [#renders](https://ogdynamic.com/docs#renders).

## Workflow

1. **Create** — `list_templates`, then `create_canvas` with a required `name` (the template's own name is the usual choice): from `template: {ident_name}` (takes the template's size) or blank with `width`+`height` (1–1920 px) — never both. A template creates its **whole package** by default; see Template packages.
2. **Read first** — `get_canvas` returns metadata, `override_fields`, `image_url`, `updated_at`, and variant designs; its default `view: "summary"` omits `background` and `items` — pass `view: "full"` to read the document before editing. Always fetch before writing.
3. **Edit** — `update_canvas` (also `name`, `width`, `height`, `status`: `"public"` | `"private"`, `background`). `items` **replaces the whole tree** — send it complete, never a patch. Every call carries `updated_at` from your latest read; a conflict error means it changed elsewhere — `get_canvas` again, rebuild on the fresh `items`, retry with the fresh stamp.
4. **Serve** — every canvas has a permanent `image_url`: `{OGDYNAMIC_URL}/c/{id}`. Public canvases render directly: `?{fieldId}=value&format=png|webp|jpeg&config[intent]=og|twitter`. Percent-encode values (raw `<`, `>`, `"`, or spaces are a 400); `format` defaults to `png` and an unknown value falls back to it (`config[format]` wins over `format`); `_variant={slug}` paints one of its designs. **Never `create_render` just to get a URL for a public canvas.**
5. **Publish private canvases** — a private URL 403s; one `create_render` publishes it with overrides baked in. Renders are idempotent (SHA-256 of canvas + override + design) and **track the live canvas** — create a new one only for a *different* override set or design; check `list_renders` first.

## Template packages

A template is a **package** when it ships `variants` (up to 20 designs) or `extensions` (`slideshows`, up to 5). `list_templates` rows show what each one ships — `variants_count`, `extension_types`, and `variants: [{slug, name, width, height}]` — and its `type` filter narrows the list: `"single"`, `"variants"`, or `"slideshows"`.

- `scope: "template"` (the default) — the base canvas, one variant per template variant (same slugs and names), and every slideshow. The response adds `variants: [{id, name, slug, variant_url, edit_url}]` and `extensions: {slideshows: [{id, name, image_url, loop_count, frames_count}]}`.
- `scope: "design"` + `active_variant: {slug}` — one standalone canvas from a single design (the base design when `active_variant` is omitted); no variants, no slideshows. An unknown slug is an error, never a fallback.

Check `variants_count` / `extension_types` before creating: a package turns one call into several canvases, and deleting its base later needs `confirm_variants`.

## Variants

A **variant** is a sibling design filed under a base canvas — a full document (background + `items`) with its own id. The base's URL picks the design with a reserved param, so an integration embeds the base id once and swaps designs by editing one param:

```text
https://cdn.ogdynamic.com/c/{baseId}?{fieldId}=value               // base design
https://cdn.ogdynamic.com/c/{baseId}?_variant=dark&{fieldId}=value // variant "dark"
```

Reach for variants when one canvas needs same-size, same-field designs — light/dark themes, seasonal skins, A/B tests, the frames of a slideshow. For an unrelated canvas, `duplicate_canvas` (new id, new URL) instead.

- **Create** — `create_canvas_variant`: `canvasId` (**base** id) + `variant_slug` for public families; `name` and `source` (a sibling variant id to copy; default = base) are optional — an omitted `name` becomes `"{base} — {slug}"`.
- **Edit** — `get_canvas {id: variantId, view: "full"}`, then `update_canvas {id: variantId, items, updated_at}` — a variant is edited like any canvas.
- **Serve (public)** — the variant's `variant_url`: `/c/{baseId}?_variant={slug}&_updatedAt={stamp}`. The stamp is the variant's own; the render service gives `_updatedAt` no meaning, so the URL works with or without it.
- **Pin / publish (private)** — `create_render` with `canvasId` = **base** id + `variantId` → `/c/{baseId}?_key={hash}`.

**Family rules**

- **`fieldId`s stay identical across the family** — they are the contract integrations send. `create_render` validates overrides against the *base* canvas's fields whichever `variantId` is frozen, and URL overrides only hit ids the painted design declares.
- **Same `width`/`height` as the base.** Resizing never propagates — resize every member.
- **Privacy lives on the base**: its `status` flips the whole family; `update_canvas` rejects `status` on a variant. A private family has no public handle — publish through `create_render`. MCP can neither add nor change a slug later (only the web editor can), so set one at creation if the family may go public.
- **Slug**: `a-z`, `0-9`, `-`, `_`; 1–30 chars; starts and ends alphanumeric; unique per base. It is part of public URLs — pick it deliberately.
- **One level only**: no variants of variants; `duplicate_canvas` rejects a variant (use `create_canvas_variant` + `source`) and copies a base's document without its variants.
- **Reads**: `list_images {type: "canvas"}` lists base canvases only — rows carry `{id, type: "canvas", name, status, width, height, image_url, updated_at}` plus `variants: [{id, name, variant_slug, updated_at}]` when the base has variants (no `variants_count`). `get_canvas` on a base adds `variants` in that same shape when it has any; on a variant it adds `parent_id`, `variant_slug`, and (when set) `variant_url`.
- **Deletes**: `delete_canvas` on a base with variants errors until re-run with `confirm_variants: true` (removes the whole family, slideshows included). One variant by its id is an ordinary delete; renders and slideshow frames that used it fall back to the base design.

**Gotchas**

- A variant's `image_url` (`/c/{variantId}`) **404s** — only `variant_url` and keyed render URLs serve it.
- `create_render` and `list_renders` take the **base** `canvasId`; a render minted against a variant id gets a dead URL.
- An unknown slug (typo, deleted variant) silently paints the **base** design — no error. Verify swaps visually.
- Never combine `_variant` with `_key` (400). A render freezes *which* design is painted, not its content — edits to the variant still flow through.

## Document format

Top level: `width`, `height` (px, 1–1920), `background` (Fill), `items` (nodes).

### Fill

Plain color, gradient, or layered CSS gradients. The canvas root carries one; every node can carry its own (`background`). Always an **object, never a list**, with only these four keys — unknown keys anywhere (fill, gradient, stop, image) are rejected. Keep all three branches populated even when inactive (the editor's fill-switcher depends on it).

```jsonc
{ "kind": "solid",               // "solid" | "gradient" | "image" — required
  "color": "#0f172a",            // solid branch: any CSS color, ≤128 chars
  "gradient": { "type": "linear", "angle": 135,   // "linear" | "radial"; angle in degrees, linear only
      "stops": [ { "color": "#4f46e5", "position": 0 },   // rendered in order, position 0–100
                 { "color": "#0f172a", "position": 100 } ] },
  "image": { "source": null } }  // image branch: raw CSS background-image, ≤4096 chars
```

- `solid`: renders `color`.
- `gradient`: renders `gradient` — `type`, `angle`, ordered `stops`.
- `image`: renders `source` — layered/repeating CSS gradients the other branches can't express, e.g. a grid: `"repeating-linear-gradient(0deg, transparent 0 31px, rgba(148,163,184,.2) 31px 32px), repeating-linear-gradient(90deg, …)"`. Pair with `backgroundSize` / `backgroundPosition` / `backgroundRepeat`.

**Gotchas:** an `image` fill ignores `color` — it is **not** composited under the layers; end layered strings with an opaque base (`…, linear-gradient(#f8fafc, #f8fafc)`). **Remote photos are not supported in fills — `url()` does not render. Photos go in image nodes (`src`).**

### Node

Strict 11-key allow-list; unknown keys anywhere are rejected:

```jsonc
{
    "id": "tpl-title",   // required, non-empty, ≤100 chars, unique in the document
    "type": "text",      // "text" | "image" | "group" | "shape"
    "name": "Title",     // label (layers panel), ≤100 chars
    "style": {},         // camelCase CSS — position and size live here, never x/y
                         //   or first-class width/height: style.width/height is the
                         //   only form the editor overlay/inspector read; px number
                         //   or CSS length string ≤64 chars ("100%"). Omit the key
                         //   entirely when the node has no styling — never an empty
                         //   object. Backgrounds do NOT live here — colors/gradients/
                         //   patterns go in the `background` Fill (backgroundSize/
                         //   Position/Repeat are the style-level companions of an
                         //   image Fill)
    "text": "Hello",     // text nodes only, ≤10,000 chars
    "src": "https://…",  // image nodes only, remote http(s) URL, ≤2048 chars — the only way to render a photo
    "svg": "<svg …>",    // shape nodes only: sanitized SVG markup, ≤20,480 bytes; a shape
                         //   is a leaf — no children, and dynamic/fieldId are invalid on it
    "children": [],      // group nodes only — never on a shape (see Shapes)
    "dynamic": true,     // content swappable at render time (invalid on shape nodes)
    "fieldId": "title",  // override key, `[a-zA-Z0-9][a-zA-Z0-9_]{0,63}`, no leading `_`
    "background": {},    // per-node Fill, same contract as the root
}
```

**Text gotchas:** `text: ""` and whitespace-only text render as **nothing** (the bundled schema rejects both). For invisible solid-color boxes and dashed/gradient decorations, use a **group** node with a `background` Fill instead (a Fill renders at the group's style `width`×`height`; a text node with only a background collapses).

### Layout — flex-first, absolute-last

There is no `x`/`y` on a node: **`style.left` is the x coordinate and `style.top` is the y coordinate**, and only `position: "absolute"` nodes use them — they anchor to the canvas. Everything else is flow-positioned and moved by flex layout (order, margins, gap), never coordinates. Default to a single flex tree; absolute is only for decorative fixed-size motifs whose position is independent of content length — pair them with a `relative` body and `zIndex` so they don't paint over the content (see position rules below).

The canonical document shape — one root Body group, a flexGrow main row, a flow-pinned footer:

```jsonc
"items": [{
    "id": "body", "type": "group",
    "style": { "width": "100%", "height": "100%", "display": "flex",
               "flexDirection": "column", "padding": "88px 80px 40px" },
    "children": [
        // Main row — flexGrow 1 pushes the footer to the bottom edge
        { "id": "main", "type": "group",
            "style": { "display": "flex", "flexGrow": 1 },
            "children": [
                // Copy column — stacks by gap, shrink-wraps via alignItems flex-start
                { "id": "col", "type": "group",
                    "style": { "display": "flex", "flexDirection": "column", "gap": 24, "alignItems": "flex-start" },
                    "children": [
                        // badge pill: the TEXT node styled directly — a solid background Fill,
                        // borderRadius 999, padding "6px 14px", textTransform uppercase
                        // title: dynamic, width ~660, lineClamp 3, textOverflow "ellipsis"
                        // description: dynamic, lineClamp 4, ellipsis
                    ] },
                // Fixed-width panel — logo, photo, or motif
                { "id": "panel", "type": "group",
                    "style": { "width": 360, "display": "flex",
                               "alignItems": "center", "justifyContent": "center" } }
            ] },
        // Footer — pinned by flow as the sibling after the flexGrow row
        { "id": "footer", "type": "group",
            "style": { "width": "100%", "display": "flex",
                       "justifyContent": "space-between", "alignItems": "center" } }
    ] }]
```

- **Content drives position** — stack copy with `gap`, never a hardcoded `top`; a 2-line vs 3-line title must reflow automatically.
- Pin footers by flow: sibling after a `flexGrow: 1` main row, or `marginTop: "auto"` inside a full-height column.
- `alignItems: "flex-start"` on columns so pill/text children shrink-wrap (stretch is the default); override per child with `alignSelf`.
- Guard overflow: every dynamic text gets `lineClamp` + `textOverflow: "ellipsis"` sized for the worst case.
- Edge padding for 1200×630: 80px sides, ≥40px bottom, 64–96px top.
- Photos are image nodes (`src` + px `width`/`height` + `objectFit: "cover"`); for a darkening overlay, lay a group with a semi-transparent gradient `background` above the photo, not a fill `url()`. The render service fetches `src` itself: it must answer an image by magic bytes (png, jpeg, gif, webp, svg) within 10 MiB and 24 megapixels — larger images are downscaled to a 1920 px longest edge, and a URL that fails (404, not an image, oversize) is blocklisted for an hour, so fix the URL instead of retrying it.

### Style properties

CamelCase CSS passed verbatim to the rendering engine. Values are scalar (string, number, boolean); a **bare number means `px`** except for the unitless properties (`opacity`, `zIndex`, `fontWeight`, `flexGrow`, `flexShrink`, `lineHeight`, `order`, `aspectRatio`, `lineClamp`); strings allow `%`, `ch`, and 1–4 value shorthands where noted. Colors are any CSS color (hex, `rgb()`, `hsl()`, named).

The complete machine-readable inventory — every property, enum, and cap — is **`schema.json`**, the JSON Schema (draft-07) file next to this skill. It mirrors the structure of the app's `resources/canvas-templates/schema.json` (update both in lockstep) and rejects unknown keys and values, so **validate before sending**: each node of `items` against `#/definitions/CanvasNode`, the root fill against `#/definitions/Fill` — the schema's top level describes template files (`ident_name`, `category`, …), which the tools never accept. The rules the schema cannot teach:

- `position`: omit it for normal flow — flex/grid children are placed by the flow and never need `left`/`top`. `absolute` + `left`/`top` escapes the flow (decorations); `relative` anchors them. **Floating absolute elements beside a content body**: give the body `position: "relative"` — a non-positioned body paints below absolutely positioned siblings no matter the order, so the floats cover the content; with the body `relative`, sibling order and explicit `zIndex` control the stack. Never write `static` (it is the default), never `fixed`, and never `bottom`/`right`/`inset` — `left`/`top` are the only anchors.
- `width`/`height` are style properties (`style.width`/`style.height`) — there is no first-class size key; the editor overlay and inspector read exactly the style.
- **Image and shape nodes: always size in px** — give both `style.width` and `style.height` as bare px numbers (`"width": 320, "height": 320`).
- **Styles are all-or-nothing per node**: the engine parses a node's declarations as one block, so a single invalid value on a recognized property drops **every** style on that node. A node that renders completely unstyled has a bad value — typically a 3D transform, or a one-argument `translate(10px)` / `skew(10deg)` (both take two; use `translateX` / `skewX`).
- `padding`/`margin`/`borderWidth` accept 1–4 value shorthand strings (`borderWidth` order: top right bottom left); every other property is a longhand (no all-in-one `border:` — pair `borderWidth` with `borderStyle` + `borderColor`).
- `borderRadius` takes 1–4 values and the elliptical `widths / heights` blob syntax (`"62% 55% 45% 58% / 38% 45% 55% 42%"`); per-corner keys only when a single corner must differ.
- `backgroundImage` is layered/repeating CSS gradients only — `url()` does not render (see Fill).
- Dynamic text pairs `lineClamp` with `textOverflow: "ellipsis"` so overrides truncate instead of overflowing. Never `maxLines`: it compiles to a property that only clamps inside a fragmentation context, so the text overflows.

### Shapes

A shape node is one `<svg>` document — how icons, blobs, waves, and decorative artwork get drawn without a photo. It is a **leaf**:

```jsonc
{ "id": "motif-disc", "type": "shape", "name": "Disc",   // id, type, name, style, svg — no other keys
  "style": { "position": "absolute", "left": 40, "top": 40, "width": 280, "height": 280 },
  "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 300 300\"><circle cx=\"150\" cy=\"150\" r=\"150\" fill=\"#818cf8\"/></svg>" }
```

- **Never `children` on a shape — not even `[]`.** The key alone fails validation (`dynamic` and `fieldId` are out too: shapes can't be overridden). `children` is a group key: group nodes only, never a text, image, or shape node.
- **One motif per shape node.** Neither one giant SVG holding the whole banner nor a node per circle — split along the lines a person would edit: a disc, a ring, a wave, a logo, or a confetti field whose many paths stay inside one SVG. Each shape is its own editor layer (name, position, size, SVG source, color pickers), so a motif can be moved, resized, recolored, or swapped alone, while the parts of one SVG only ever move together. Group related shapes under a named group; the shipped templates hold 1–4 shapes per group, typically a few hundred bytes of markup each.
- **Every shape is self-contained.** Internal ids are namespaced with the node id at save, so `url(#…)` and `<use href="#…">` resolve only inside the same node's markup — each shape carries its own `<defs>`; gradients and clip paths can't be shared between nodes.
- **Sizing**: `style.width`/`height` (px) size the box and a `viewBox` scales the markup into it, letterboxed by default (`xMidYMid meet`) — include a `viewBox` and match the box to its aspect; root `width`/`height` are stripped at save.
- **What survives the save-time sanitizer**: `svg`, `g`, `path`, `rect`, `circle`, `ellipse`, `line`, `polyline`, `polygon`, `text`, `defs` with gradients / `clipPath` / `mask`, `use`; presentation attributes written inline (`fill`, `stroke`, `stroke-width`, `opacity`, `fill-opacity`, `transform`…). Stripped: `class`, `style`, `<style>`, `<filter>`, `<pattern>`, `<image>`, `stroke-dasharray`, `data-*`/`aria-*`, external references — and `fill="url(#…)"` outlives the `<pattern>` it pointed to, so artwork that leans on any of these degrades without an error. An element with no `fill` of its own or inherited paints **black**; write `fill="none"` for stroke-only work.
- **Copy never goes in SVG `<text>`** — `font-family`, `font-size`, `font-weight`, and `text-anchor` are stripped, so it can't be styled. Use text nodes.
- **Keep it recolorable.** The editor gives a shape one color picker per distinct `fill`/`stroke` value. Paint on the root `<svg>` or a `<g>` so children inherit — few values, one-click recolors — and write each color one way (`#818cf8` and `rgb(129, 140, 248)` are two pickers). Gradient `stop-color`s get none.
- **Banners: add color.** On a banner or email header, dress the copy with a few colorful shapes — discs, rings, waves, sparkles, a grid — as absolute shapes behind the content (see position rules), bleeding off the edges where it helps; soften a large one with `fill-opacity` so the copy stays readable.
- **Default palette: Tailwind CSS.** When the user names no colors, work from the Tailwind palette (e.g. `indigo-500`, `teal-400`, `slate-900`): one gray plus one or two accent hues, written as hex. **Lighter shades read better on dark canvases** — take accents and shapes from the 300–400 range there (700+ blends in); on a light canvas use 500–600.

### Fonts

The render service registers a large font set — the canonical list is the fonts index (`https://cdn.ogdynamic.com/fonts/index.json`), far too big to inline here. `fontFamily` must be an **exact registered family** — capitalized Google Fonts name (`"Inter"`, `"Space Grotesk"` — never slugs like `inter` and never unregistered families like `Helvetica`). `fontWeight`: keywords `normal` (=400) / `bold` (=700) or any weight in the family's range below; a weight the family doesn't ship silently falls back to its nearest face.

**Before using any font not in the table below, verify it** with the bundled checker (`scripts/fonts.py` next to this SKILL.md; exit 1 = not registered):

```bash
python3 <skill-dir>/scripts/fonts.py check "Space Grotesk"  # exact / slug match + weights
python3 <skill-dir>/scripts/fonts.py search mono            # substring search over all families
python3 <skill-dir>/scripts/fonts.py list                   # every registered family
```

Popular families (verified against the index):

| Family | Weights | Family | Weights |
| --- | --- | --- | --- |
| Inter | 100–900 | Quicksand | 300–700 |
| Roboto | 100–900 | Hanken Grotesk | 100–900 |
| Open Sans | 300–800 | Public Sans | 100–900 |
| Montserrat | 100–900 | Heebo | 100–900 |
| Poppins | 100–900 | Inter Tight | 100–900 |
| Lato | 100, 300, 400, 700, 900 | Playfair Display | 400–900 |
| Nunito | 200–1000 | Merriweather | 300–900 |
| Work Sans | 100–900 | Lora | 400–700 |
| DM Sans | 100–1000 | PT Serif | 400, 700 |
| Figtree | 300–900 | Libre Baskerville | 400–700 |
| Manrope | 200–800 | EB Garamond | 400–800 |
| Rubik | 300–900 | Cormorant Garamond | 300–700 |
| Plus Jakarta Sans | 200–800 | Crimson Text | 400, 600, 700 |
| Outfit | 100–900 | Noto Serif | 100–900 |
| Urbanist | 100–900 | Source Serif 4 | 200–900 |
| Sora | 100–800 | JetBrains Mono | 100–800 |
| Lexend | 100–900 | IBM Plex Mono | 100–700 |
| Space Grotesk | 300–700 | IBM Plex Sans | 100–700 |
| Oswald | 200–700 | Source Sans 3 | 200–900 |
| Bebas Neue | 400 | Fira Sans | 100–900 |
| Anton | 400 | Geist | 100–900 |
| Archivo | 100–900 | Caveat | 400–700 |
| Raleway | 100–900 | Dancing Script | 400–700 |
| Karla | 200–800 | Pacifico | 400 |
| Mulish | 200–1000 | Lobster | 400 |

## Limits

Validation is strict — a passing document always renders, so fix errors instead of retrying blind. Enforced on every write (editor save and `update_canvas` share the rules).

| Constraint                     | Limit                                                 |
| ------------------------------ | ----------------------------------------------------- |
| Canvas sides                   | 1–1920 px                                             |
| Nodes per doc                  | 500                                                   |
| Nesting depth                  | 32                                                    |
| `text`                         | 10,000 chars                                          |
| `src`                          | 2,048 chars                                           |
| `svg` (shape nodes)            | 20,480 bytes (20 KB) after sanitization; 512 KB raw   |
| `fieldId`                      | `[a-zA-Z0-9][a-zA-Z0-9_]{0,63}`                       |
| `variant_slug`                 | 1–30 chars, unique per base                           |
| Variants / slideshows per template | 20 / 5                                            |
| Style values                   | scalar, ≤2000 chars each                              |
| Fill `color` / stop `color`    | ≤128 chars                                            |
| Fill `source`                  | ≤4096 chars                                           |
| `id` / `name` (node, canvas)   | ≤100 chars                                            |
| Node size strings              | ≤64 chars                                             |

## Dynamic overrides

- **URL** (public canvases): `?{fieldId}=value` replaces the node's `text` (or `src` for an image node); a `POST /c/{id}` JSON body `{fieldId: value}` wins over query params. Params matching no dynamic field are ignored and never change the render.
- **Renders** (`create_render` `override`, at least one entry): `{fieldId: {…}}` — **content-only**: text layers take `content` (≤2000 chars), image layers `src` (URL, ≤2048 chars). Groups take nothing, and colors/fills can't be overridden — they are static design; vary them with a variant. Unknown fields or wrong props are **rejected** with the list of what the canvas actually has (`get_canvas` → `override_fields`: `field`, `name`, `type`, `default`).
- **Defaults must be publishable**: fill dynamic layers with realistic final-quality copy (fetch the target page's `og:title`/`og:description` when personalizing) — never lorem ipsum or placeholders.
- **One template per site section, not per page** (home, blog post, product…): sibling pages vary only via query params; a new page must never require a new design.

## Conventions

- Every node gets `id`, `type`, `name`; `children` on group nodes only — **never on a shape**; every `background` is a complete Fill (all three branches).
- Build the flex-first skeleton from Layout; style pills directly on the text node (a solid `background` Fill + `borderRadius` + vertical-centering `padding`) — never a wrapper group around lone text.
- Prefer one `borderRadius` (1–4 values, elliptical `w / h` for blobs) over per-corner keys; per-corner only when one corner differs.
- **Dividers**: never a dedicated node — give the nearest element a border instead: `borderWidth` (single value = all sides, or 4 values `"top right bottom left"`, e.g. `"0 0 1px 0"` for a bottom rule, `"0 0 0 1px"` for a left rule) + `borderStyle: "solid"` + `borderColor`. Add a sized group node with a solid `background` only when the line must be narrower than that element.
- **Banners, email headers, decorative motifs**: draw them as shape nodes — a few colorful shapes behind the copy, one motif per node. Shapes has the markup rules, sizing, and the default palette.
- Pick a **three-role font set** from the registered table: display family for headings, body for descriptions, mono for kickers/tags/footers.
- Mark main copy `dynamic: true` with readable `fieldId`s (`title`, `author`, `cta`); use readable unique ids (`tpl-title`).
- **Variants restyle, never rewire**: start from the base (or a sibling) and change fills, colors, fonts, and layout — keep node `id`s, `fieldId`s, and canvas size.
- Never: `x`/`y`, first-class `width`/`height` keys (sizes live in the style), `style.backgroundColor`/`style.backgroundImage` (backgrounds live in the Fill), kebab-case styles, CSS shorthands (`border:` → `borderWidth` + `borderStyle` + `borderColor`), nested style values, invented keys, `maxLines`, `_`-prefixed fieldIds, `url()` in any background (photos are image-node `src`), hardcoded image-service URLs (use returned `image_url`s).

## Pre-flight QA

- Every node checked against `schema.json`'s `CanvasNode`: Fill objects complete (all three branches, `stops`); no shorthand/kebab keys; nothing outside the 11-key node list; sizes in the style, never first-class; image and shape nodes sized with px `width` + `height`; backgrounds in the Fill, never `style.backgroundColor`; `children` on group nodes only — a shape must not carry the key at all (not even `[]`), nor `dynamic`/`fieldId`; shape markup sticks to the allow-listed elements and attributes, with an explicit `fill` on every painted element.
- No empty/whitespace-only `text`; dynamic copy has `lineClamp` + ellipsis; no 3D transforms or one-argument `translate`/`skew`; footer pinned by flow, not `top`.
- Render downloaded and visually checked with ≥2 content variations (short + long override values), plus `config[intent]=twitter` when that target matters; every variant checked through its own `variant_url`.
- Exports roundtrip: strip server fields (`id`, `image_url`, `override_fields`, `parent_id`, `variant_slug`, `variants`, `variant_url`, timestamps); no `null` node or style values.

## Tools

| Tool                    | Purpose                                                                                                              |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `list_templates`        | Starting points: `ident_name`, name, size, category, `variants_count`, `extension_types`, `variants`; `category` / `type` filters |
| `list_images`           | Base canvases, slideshows, and rule sets; `type` picks one kind; canvas rows include `variants`; filters below                     |
| `get_canvas`            | Metadata + `override_fields` + `image_url` + variant metadata; `view: "full"` adds `background` and `items`                          |
| `create_canvas`         | Required `name`; from `template` (+ `scope`, `active_variant`) or blank (`width` + `height`); returns `edit_url` and any provisioned `variants` / `extensions` |
| `create_canvas_variant` | New design under a base: `canvasId` + `variant_slug` (public families); optional `name`, `source`                     |
| `duplicate_canvas`      | Copy a base canvas by `id` — rejects variants, never copies them                                                     |
| `update_canvas`         | `name`, `width`, `height`, `status` (`"public"`/`"private"`), `background`, `items`; needs `updated_at`              |
| `delete_canvas`         | Delete by `id`; `confirm_variants: true` when it has variants (takes the family and its slideshows)                  |
| `create_slideshow`      | Frame sequence on a **public** base canvas: `canvasId` + `name` + `loop_count` + `frames`                            |
| `update_slideshow`      | Replace a slideshow's `name`, `loop_count`, and whole `frames` by `id`; no `updated_at` stamp                        |
| `delete_slideshow`      | Delete a slideshow by `id`; the canvas and its designs stay                                                          |
| `get_rule_set`          | Read a rule set's configuration and `updated_at`; `list_images {type: "rule_set"}` finds its id                      |
| `create_rule_set`       | Create a rule set from its whole configuration (`name`, optional `timezone`, `rules`, `default_target`)              |
| `update_rule_set`       | Replace a rule set's whole configuration; needs `updated_at`; targets canvases/variants or slideshows                |
| `create_render`         | Publish a private canvas / pin an override set: `canvasId` + `override`, optional `variantId`                        |
| `list_renders`          | Renders of one canvas (`canvasId` required); rows carry `variant_id`                                                 |
| `delete_render`         | Delete by hash `id`                                                                                                  |

`list_images` is cursor-paginated — 10 rows per page by default, `limit` up to 200; pass `cursor` from `next_cursor` while `has_more` is true. `list_templates` and `list_renders` paginate the same way, 10 by default, `limit` up to 50. `list_images` mixes canvases, slideshows, and rule sets unless `type` picks one kind; `status`, `width`, and `height` filter canvases only, and `canvasId` narrows to one base canvas's slideshows (see the `ogdynamic-slideshow` skill). Rule-set tools are covered in the `ogdynamic-ruleset` skill. All tools operate only on the authenticated user's own images.

## Example

1200×630, flex skeleton, badge + overridable headline:

```jsonc
{
    "width": 1200, "height": 630,
    "background": { "kind": "gradient", "color": "#0f172a",
        "gradient": { "type": "linear", "angle": 135, "stops": [
            { "color": "#4f46e5", "position": 0 }, { "color": "#0f172a", "position": 100 }] },
        "image": { "source": null } },
    "items": [{
        "id": "body", "type": "group", "name": "Body",
        "style": { "width": "100%", "height": "100%", "display": "flex",
                   "flexDirection": "column", "justifyContent": "center", "padding": "80px" },
        "children": [
            { "id": "badge", "type": "text", "name": "Badge",
              "background": { "kind": "solid", "color": "#14b8a6", "gradient": { "type": "linear", "angle": 135, "stops": [] }, "image": { "source": null } },
              "style": { "color": "#042f2e", "fontFamily": "Inter",
                         "fontSize": 20, "fontWeight": "600", "padding": "8px 16px",
                         "borderRadius": 9999, "textTransform": "uppercase" },
              "text": "v2.0 is live" },
            { "id": "headline", "type": "text", "name": "Headline",
              "dynamic": true, "fieldId": "title",
              "style": { "width": 900, "color": "#f8fafc", "fontFamily": "Space Grotesk", "fontSize": 72,
                         "fontWeight": "700", "lineHeight": 1.1, "marginTop": 24,
                         "lineClamp": 3, "textOverflow": "ellipsis" },
              "text": "Ship OG images like a pro" }
        ] }]
}
```

Adding a dark variant to that canvas (`01J…`):

```jsonc
create_canvas_variant { canvasId: "01J…", name: "Launch card — dark", variant_slug: "dark" }
// → { id: "01K…", name: "Launch card — dark", parent_id: "01J…", variant_slug: "dark",
//     variant_url: "https://cdn.ogdynamic.com/c/01J…?_variant=dark&_updatedAt=…" }

get_canvas { id: "01K…", view: "full" }         // starts as a copy of the base — restyle it
update_canvas { id: "01K…", updated_at: "…",    // same node ids, fieldIds, and 1200×630
    background: { /* dark gradient Fill */ },
    items: [ /* the same tree with a dark palette */ ] }

// One base id everywhere; only the design selector differs.
// https://cdn.ogdynamic.com/c/01J…?title=Hello                  → base design
// https://cdn.ogdynamic.com/c/01J…?_variant=dark&title=Hello    → dark design
create_render { canvasId: "01J…", variantId: "01K…",
                override: { title: { content: "Hello" } } }    // pinned → /c/01J…?_key=…
```

Taking one design out of a package instead of the whole set:

```jsonc
create_canvas { name: "Flash Sale — Animated Banner", template: "emailFlashSaleSlideshow",
                scope: "design", active_variant: "offer" }    // → one standalone 1200×500 canvas
```
