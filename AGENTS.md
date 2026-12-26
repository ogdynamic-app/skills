# AGENTS.md

This repo distributes agent **skills** for [ogdynamic](https://ogdynamic.com), the OG image platform. It is not an application codebase — there is nothing to build or test here; keep edits limited to skill content.

## The skills

- [`ogdynamic-canvas/SKILL.md`](ogdynamic-canvas/SKILL.md) — designing ogdynamic canvases (OG/social images, banners): document format, validation limits, fonts, flex-first layout, SVG shapes, dynamic overrides, variants, template packages, renders. **Read it before authoring or editing any canvas `items` tree.**
- [`ogdynamic-slideshow/SKILL.md`](ogdynamic-slideshow/SKILL.md) — slideshows (animated GIFs stepping through a canvas's variant designs): the slideshow MCP tools (list, create, update, delete), slideshow template packages, the `/g/{id}` URL, frame and loop limits, GIF design rules. Builds on the canvas skill.
- [`ogdynamic-ruleset/SKILL.md`](ogdynamic-ruleset/SKILL.md) — rule sets (one permanent `/r/{id}` URL serving a different image per request by query param, device, or schedule): the rule-set MCP tools (`list_images`, `get_rule_set`, `create_rule_set`, `update_rule_set`), configuration shape, condition fields/operators/values, evaluation, timezones, targets and defaults, limits, and URL behavior. Builds on the canvas skill (and slideshow skill for GIF targets).
- [`ogdynamic-canvas/schema.json`](ogdynamic-canvas/schema.json) — machine-readable contract (every style property, enum, and cap). Validate each node of `items` against its `CanvasNode` definition before sending it to any tool.
- `ogdynamic-canvas/scripts/fonts.py` — font checker. `fontFamily` must be an exact registered family from <https://cdn.ogdynamic.com/fonts/index.json>; verify with `check "<Family>"` (exit 1 = not registered).

## Working in this repo

- The canvas contract mirrors the ogdynamic app (Laravel) and its render service. When those change, update the skills here: `ogdynamic-canvas/schema.json` mirrors the structure of the app's `resources/canvas-templates/schema.json` (same keys, enums, and limits; descriptions may differ and never name the rendering engine), and the app's MCP server points agents at this repo.
- Keep each `SKILL.md` token-lean; put exhaustive data in `schema.json` or the scripts, not prose.
- Rendering-engine details (supported CSS, fonts) are verified against the render service source when in doubt — do not guess CSS behavior. Tool and URL facts (params, defaults, what MCP can do) are verified against the app's `app/Mcp/Tools/` and the render service's route handlers the same way.

## Installing the skills (per platform)

| Platform | Install |
| --- | --- |
| Claude Code | `/plugin marketplace add ogdynamic-app/skills`, then `/plugin install ogdynamic@ogdynamic` |
| ZCode | Plugin Marketplace → Add marketplace → `ogdynamic-app/skills` |
| Gemini CLI | `gemini extensions install https://github.com/ogdynamic-app/skills` |
| Codex CLI | `npx skills add ogdynamic-app/skills --skill ogdynamic-canvas -a codex` (or `--skill ogdynamic-slideshow`, `--skill ogdynamic-ruleset`; or copy into `~/.codex/skills/`) |
| ChatGPT | custom MCP connector `https://ogdynamic.com/mcp/canvas` (OAuth) + upload the `ogdynamic-canvas/` (and `ogdynamic-slideshow/`, `ogdynamic-ruleset/`) folder(s) as a skill via ChatGPT's build-skills flow (same Agent Skills standard) |
| Any agent (skills CLI) | `npx skills add ogdynamic-app/skills --skill ogdynamic-canvas` (or `--skill ogdynamic-slideshow`, `--skill ogdynamic-ruleset`) |
| Manual | copy `ogdynamic-canvas/` (and `ogdynamic-slideshow/`, `ogdynamic-ruleset/`) into the agent's skills directory (`.agents/skills/`) |
