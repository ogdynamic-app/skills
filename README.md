# ogdynamic-skills

Agent skills for [**ogdynamic**](https://ogdynamic.com/), the OG image platform. They teach AI agents how to design canvases, generate OG images, build slideshows, and configure rule sets for ogdynamic users.

## Skills

| Skill    | Path                          | For                 | What it covers                                                                                                                                                          |
| -------- | ----------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ogdynamic-canvas` | [`ogdynamic-canvas/`](ogdynamic-canvas/SKILL.md) | ogdynamic app users | Designing canvases and OG images: starting from templates and template packages, editing designs, fonts, colors, layouts, SVG shapes and banners, dynamic content, variant designs (alternate themes behind one image URL), and publishing. `SKILL.md` carries 50 popular fonts with weights; bundled `scripts/fonts.py` checks any other family against the full registered set (`cdn.ogdynamic.com/fonts/index.json`), and `schema.json` holds every style option and size limit. |
| `ogdynamic-slideshow` | [`ogdynamic-slideshow/`](ogdynamic-slideshow/SKILL.md) | ogdynamic app users | Slideshows — animated GIFs that step through a canvas's variant designs at `/g/{id}`: the slideshow tools (`list_images`, `create_slideshow`, `update_slideshow`, `delete_slideshow`), slideshow template packages, designing frames, personalizing by URL, frame and loop limits, and GIF design rules. |
| `ogdynamic-ruleset` | [`ogdynamic-ruleset/`](ogdynamic-ruleset/SKILL.md) | ogdynamic app users | Rule sets — one permanent `/r/{id}` image URL serving a different image per request: the rule-set tools (`get_rule_set`, `create_rule_set`, `update_rule_set`, listed by `list_images`), configuration shape, condition fields, operators and values, evaluation, timezones, targets and defaults, limits, and URL behavior. |

## Installing

| Platform | How |
| --- | --- |
| Claude Code | Plugin marketplace (below) |
| ZCode | Plugin marketplace (below) |
| Gemini CLI | `gemini extensions install https://github.com/ogdynamic-app/skills` |
| Codex CLI | `npx skills add ogdynamic-app/skills --skill ogdynamic-canvas -a codex`, or copy into `~/.codex/skills/` |
| ChatGPT | MCP connector + skill (below) |
| Cursor, Copilot, opencode, Amp, … | `AGENTS.md` at the repo root — clone the repo (or point your agent at it) and the agent picks up the skill pointers automatically |
| Any agent | Skills CLI (below) or manual copy (below) |

### As a plugin (marketplace)

This repo is a plugin marketplace — add it once, install the plugin, and every skill in it lands in your agent. In Claude Code (or the ZCode plugin panel), click **Add marketplace** and enter the GitHub repo `ogdynamic-app/skills`, or run:

```
/plugin marketplace add ogdynamic-app/skills
```

Then install the plugin (UI: **marketplace → ogdynamic → Install**, or):

```
/plugin install ogdynamic@ogdynamic
```

Updates to this repo reach installed users through the marketplace's plugin update.

### As a Gemini CLI extension

```
gemini extensions install https://github.com/ogdynamic-app/skills
```

The extension's `GEMINI.md` context tells Gemini where the skill lives and when to read it; `gemini extensions update ogdynamic` pulls changes.

### In ChatGPT (MCP connector + skill)

ChatGPT needs both halves: the MCP connector provides the ogdynamic tools, the skill teaches it how to design canvases.

1. Add the connector — **Plugins → + → Add custom MCP server**, endpoint `https://ogdynamic.com/mcp/canvas`, sign in with OAuth (Business/Pro plans, web only).
2. Add the skill per OpenAI's [build-skills](https://learn.chatgpt.com/docs/build-skills) flow — upload the `ogdynamic-canvas/` folder (and `ogdynamic-slideshow/` or `ogdynamic-ruleset/` as needed); our SKILL.md files follow the same Agent Skills standard.

### With the skills CLI

Requires Node.js 22.20+. From your project root:

```bash
# Interactive — pick the skills and the agents to install them to
npx skills add ogdynamic-app/skills

# Just one skill
npx skills add ogdynamic-app/skills --skill ogdynamic-canvas
npx skills add ogdynamic-app/skills --skill ogdynamic-slideshow
npx skills add ogdynamic-app/skills --skill ogdynamic-ruleset

# Target a specific agent, e.g. Claude Code
npx skills add ogdynamic-app/skills --skill ogdynamic-canvas -a claude-code

# Install globally (available across projects) instead of the current project
npx skills add ogdynamic-app/skills --skill ogdynamic-canvas -g
```

### Manually

Each skill is a folder with a `SKILL.md` inside. Copy or symlink the folder into your agent's skills directory — `.agents/skills/` for the current project, `~/.agents/skills/` for all projects.
