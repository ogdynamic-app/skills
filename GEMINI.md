# ogdynamic skills (Gemini CLI extension)

When the user works on ogdynamic canvases, OG images, slideshows (animated GIFs), or social-preview images:

1. Read [`ogdynamic-canvas/SKILL.md`](ogdynamic-canvas/SKILL.md) **before** authoring or editing any canvas `items` tree — it defines the document format, validation limits, fonts, layout rules, SVG shapes, dynamic overrides, canvas variants, and template packages.
2. For slideshows — animated GIFs stepping through a canvas's variant designs — read [`ogdynamic-slideshow/SKILL.md`](ogdynamic-slideshow/SKILL.md): the slideshow tools (`list_slideshows`, `create_slideshow`, `update_slideshow`, `delete_slideshow`), the `/g/{id}` URL, frame and loop limits, and GIF design rules.
3. `fontFamily` must be an exact registered family. The full list lives at <https://cdn.ogdynamic.com/fonts/index.json>; verify a family (and its weights) with `python3 ogdynamic-canvas/scripts/fonts.py check "<Family>"` (exit 1 = not registered). Popular families with weights are already listed in the SKILL.md.
4. Validate each node of `items` against the `CanvasNode` definition in [`ogdynamic-canvas/schema.json`](ogdynamic-canvas/schema.json) before sending it to any tool.
5. Operate canvases through the ogdynamic MCP tools (`list_templates`, `get_canvas`, `create_canvas`, `create_canvas_variant`, `update_canvas`, `create_render`, …). Full docs: <https://ogdynamic.com/docs>.
