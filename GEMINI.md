# ogdynamic skills (Gemini CLI extension)

When the user works on ogdynamic canvases, OG images, slideshows (animated GIFs), rule sets, or social-preview images:

1. Read [`ogdynamic-canvas/SKILL.md`](ogdynamic-canvas/SKILL.md) **before** authoring or editing any canvas `items` tree — it defines the document format, validation limits, fonts, layout rules, SVG shapes, dynamic overrides, canvas variants, and template packages.
2. For slideshows — animated GIFs stepping through a canvas's variant designs — read [`ogdynamic-slideshow/SKILL.md`](ogdynamic-slideshow/SKILL.md): the slideshow tools (`list_images`, `create_slideshow`, `update_slideshow`, `delete_slideshow`), the `/g/{id}` URL, frame and loop limits, and GIF design rules.
3. For rule sets — one permanent `/r/{id}` image URL serving a different image per request — read [`ogdynamic-ruleset/SKILL.md`](ogdynamic-ruleset/SKILL.md): the rule-set tools (`list_images`, `get_rule_set`, `create_rule_set`, `update_rule_set`), configuration shape, condition fields/operators/values, evaluation, timezones, targets and defaults, limits, and URL behavior.
4. `fontFamily` must be an exact registered family. The full list lives at <https://cdn.ogdynamic.com/fonts/index.json>; verify a family (and its weights) with `python3 ogdynamic-canvas/scripts/fonts.py check "<Family>"` (exit 1 = not registered). Popular families with weights are already listed in the SKILL.md.
5. Validate each node of `items` against the `CanvasNode` definition in [`ogdynamic-canvas/schema.json`](ogdynamic-canvas/schema.json) before sending it to any tool.
6. Operate canvases, slideshows, and rule sets through the ogdynamic MCP tools (`list_templates`, `get_canvas`, `create_canvas`, `create_canvas_variant`, `update_canvas`, `list_images`, `get_rule_set`, `create_rule_set`, `create_render`, …). Full docs: <https://ogdynamic.com/docs>.
