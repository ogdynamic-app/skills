---
name: ogdynamic-ruleset
description: Create, edit, and debug ogdynamic rule sets — one permanent /r/{id} image URL that serves a different image per request (by query param, device, or date, time, or day of week) — through the ogdynamic MCP tools. Covers the rule-set tools (list_images, get_rule_set, create_rule_set, update_rule_set), the configuration shape, condition field types, operators and values, evaluation, timezones, targets and defaults, limits, and the /r/{id} URL. Use when the user wants one image URL that swaps designs by a query param (campaign, audience, ref, language…), mobile vs desktop, or a schedule (date, time, day of week); mentions rule sets, /r/ URLs, audience targeting, or scheduling a design. Read the ogdynamic-canvas skill first for the images a rule set serves.
---

# ogdynamic ruleset skill

A **rule set** serves a different image per request behind one permanent URL, `{OGDYNAMIC_URL}/r/{ruleSetId}`. It renders nothing of its own: the image service resolves the request against the rule set and renders the winning target's image — a **canvas** (a base design or one of its **variants**) or a **slideshow** (see the `ogdynamic-canvas` and `ogdynamic-slideshow` skills for those designs).

## The rule-set tools

Three tools on the canvas MCP server cover a rule set's whole life. `list_images` lists rule sets too (`type: "rule_set"`), cursor-paginated (default 10, `limit` max 200; pass `cursor` from `next_cursor` while `has_more`): each row is `{id, type: "rule_set", name, image_url, updated_at}`.

| Tool | Arguments | Result |
| --- | --- | --- |
| `get_rule_set` | `id` | the configuration in the exact shape `update_rule_set` takes back, plus `image_url`, `edit_url`, `updated_at` |
| `create_rule_set` | `name`; optional `timezone` (default `"UTC"`), `rules` (default `[]`), `default_target` | the new rule set — starts empty when only `name` is sent |
| `update_rule_set` | `id`, `updated_at`, `name`, `timezone`, `rules`; optional `default_target` | the updated rule set; its `/r/{id}` URL never changes |

- **`update_rule_set` replaces the whole configuration.** Send every rule you want to keep. It requires the `updated_at` from your latest `get_rule_set` of that id (optimistic lock) — a stale stamp is rejected: call `get_rule_set` again, rebuild your change on the fresh configuration and `updated_at`, and retry. Omitting `default_target` (or sending `null`) clears it.
- **Rule ids keep rules.** Create mints a fresh server id for every rule (send any unique id, ≤64 chars, as a placeholder); on update, resend a rule's stored `id` from `get_rule_set` to keep that rule — a rule sent with a new id gets a fresh minted id. Ids must be unique within the list. List order is priority.
- **Targets are ids of your own images** — from `list_images` or `get_canvas`: a canvas, a variant (`{type: "canvas", id: "<variant id>"}` — a variant is a canvas with a parent), or a slideshow (`{type: "slideshow", id}`). A missing, foreign, or wrong-kind id is rejected at save.
- **No MCP tool deletes a rule set** — delete it in the Studio (the web editor); its `/r/{id}` URL then answers 404.

## The configuration

```jsonc
{
  "name": "Spring campaign",             // required, ≤100 chars
  "timezone": "Europe/London",           // IANA zone for date/time/day_of_week; default "UTC" on create
  "rules": [                             // priority order, ≤20: first enabled rule whose conditions hold wins
    {
      "id": "mobile",                    // unique in this list, ≤64 chars
      "enabled": true,                   // a disabled rule is always skipped
      "note": "Mobile visitors",         // optional label, ≤100 chars (blank/none → null)
      "match": 1,                        // 1 = all conditions must hold (default) | 2 = any one is enough
      "conditions": [                    // ≤10; [] always holds
        { "field": { "type": 2 }, "operator": 1, "value": "mobile" }
      ],
      "target": { "type": "canvas", "id": "01J…" }   // "canvas" (base or variant) | "slideshow"
    }
  ],
  "default_target": { "type": "canvas", "id": "01J…" }  // serves when no rule wins; omit or null for none
}
```

The tools return this configuration (rule `id`s are the stored ULIDs) plus `id`, `image_url`, `edit_url`, and `updated_at` — the stamp the next `update_rule_set` needs.

## Conditions

A condition tests one fact about the request: `field` names the fact, `operator` how to compare it, `value` what to compare with.

| `field.type` | Reads | `field` | `value` | Allowed `operator` |
| --- | --- | --- | --- | --- |
| `1` param | what the query string carries | `key`: param name, `[a-zA-Z0-9][a-zA-Z0-9_]{0,63}` (no leading `_`) | text ≤200 chars; `in`/`not_in`: list of 1–100 non-empty texts (≤200 each) | `1` eq, `2` neq, `3` contains, `4` not_contains, `5` starts_with, `6` ends_with, `7` is_empty, `8` is_not_empty, `9` in, `10` not_in |
| `2` device | how the image service classifies it | — (no `key`) | `mobile`, `desktop`, or `unknown` | `1` eq, `2` neq |
| `3` date | the local calendar day | — | `YYYY-MM-DD` (a real day) | `11` after, `12` before, `1` eq |
| `4` time | the local wall clock | — | `HH:mm` (24-hour) | `11` after, `12` before, `1` eq |
| `5` day_of_week | the local weekday | — | non-empty list of `mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun` | `9` in |

- **`field` carries exactly what its type reads** — `{type, key}` for a param, `{type}` for the other four. Extra keys, a missing param `key`, or a `key` starting with `_` are rejected. `is_empty` and `is_not_empty` take no `value`.
- **Text compares trimmed and case-sensitive** against scalar query params. A param the request does not carry reads as null: `is_empty` holds; `is_not_empty`, `eq`, `contains`, `starts_with`, `ends_with`, and `in` do not; `neq`, `not_contains`, and `not_in` do.
- **Device** is inferred from the request headers: the `Sec-CH-UA-Mobile` hint (`?1` mobile, `?0` desktop), else the `User-Agent` (mobile/tablet tokens → `mobile`, desktop tokens → `desktop`). Crawlers, bots, and command-line/headless user agents (`curl`, `wget`, `python-requests`, `HeadlessChrome`, …) read as `unknown`; no recognisable `User-Agent` reads as `unknown` too. A `device == mobile` rule never matches them — give crawlers the default (or an `unknown` rule).
- **Date, time, and day_of_week** read the **current instant in the rule set's `timezone`**, not UTC: `after`/`before` are strict, `eq` exact. `date` compares the local calendar day, `time` the local clock.
- **`_`-prefixed query params are reserved** (`_format`, `_intent`, `_key`, `_variant`, …) — no condition can read them.
- An unreadable condition — an unknown field type or operator, an operator the field does not take, a value of the wrong shape (e.g. `2026-02-30`, an invalid time, a non-list weekday value), or a missing/invalid clock context — fails the **whole rule**, whichever way `match` combines its conditions; it never throws.

## Evaluation

- Enabled rules are walked top to bottom. A rule **holds** when its conditions combine the way `match` says — `1` every one, `2` any one — and an empty `conditions` list always holds.
- The first holding rule whose target can be loaded wins. A deleted or unavailable target makes that rule lose and the next rule is tried; if no rule wins, `default_target` serves when loadable. When nothing serves, the URL answers **200 with a transparent 1×1 PNG** — not an error.
- **No privacy gate:** a target's `private` status is not checked when `/r/{id}` serves it — a private canvas or slideshow target still renders. Keep anything that must stay private out of a rule set.

## The `/r/{id}` URL

```text
https://cdn.ogdynamic.com/r/{ruleSetId}                               // whatever the rules resolve to
https://cdn.ogdynamic.com/r/{ruleSetId}?campaign=spring&headline=Hi    // params read by conditions AND applied as overrides
```

- **Permanent and live.** Rule edits, target edits, privacy flips, and target deletions never change the URL; every request resolves the current configuration (`Cache-Control: no-cache`, strong ETag with 304 support, `Vary: User-Agent, Sec-CH-UA-Mobile`). There is no keyed render door and no `_variant` design selector. An unknown or deleted rule set id answers 404.
- **Params do double duty.** Plain scalar query params are what param conditions read, and they are also forwarded as dynamic-field overrides to the winning target — exactly like `?{fieldId}=value` on the target's own URL. A param the winning target does not declare is ignored for rendering; non-scalar params are skipped; `_`-prefixed and `config[…]` params are reserved controls, not condition params.
- **Output:** PNG by default. `_format` or `config[format]` selects `png|webp|jpeg` for a canvas target; `_intent` or `config[intent]` selects `og|twitter` for a canvas target. A slideshow target is always a GIF. A plain `format=` is read as a condition/override param, not as the output format.
- **A rule set has no privacy of its own**: it resolves to its configured targets; do not rely on it to hide a private target.

## Workflow

1. **Prepare the targets** — canvases (variants for alternate looks) and/or slideshows. `list_images` gives every image's `id`, `image_url`, canvas `status`, and a base canvas's `variants[].id`. A slideshow can only be created on a public base canvas (`update_canvas {id, status: "public", updated_at}` first).
2. **Read first** — `list_images {type: "rule_set"}` for the `id`; `get_rule_set {id}` for the full configuration and `updated_at`.
3. **Write whole** — `create_rule_set` with the full configuration, or `update_rule_set` with the full configuration plus `id` and the `updated_at` from step 2.
4. **Verify by request** — fetch `/r/{id}` once per rule with params that trigger it and once for the default; download and look at each image. For a device rule send a matching `User-Agent` (e.g. an iPhone UA for `mobile`).

## Example

```jsonc
create_rule_set {
  name: "Spring campaign",
  timezone: "Europe/London",
  rules: [
    { id: "mobile", enabled: true, note: "Mobile visitors", match: 1,
      conditions: [ { field: { type: 2 }, operator: 1, value: "mobile" } ],
      target: { type: "canvas", id: "01J…" } },                        // a portrait canvas or variant id
    { id: "campaign", enabled: true, note: "Campaign params", match: 1,
      conditions: [ { field: { type: 1, key: "campaign" }, operator: 9, value: ["spring", "easter"] } ],
      target: { type: "slideshow", id: "01K…" } },
    { id: "weekday", enabled: true, note: "Mon–Fri 09:00–17:00", match: 1,
      conditions: [ { field: { type: 5 }, operator: 9, value: ["mon", "tue", "wed", "thu", "fri"] },
                    { field: { type: 4 }, operator: 11, value: "09:00" },
                    { field: { type: 4 }, operator: 12, value: "17:00" } ],
      target: { type: "canvas", id: "01M…" } }
  ],
  default_target: { type: "canvas", id: "01J…" }
}
// → { id: "01N…", image_url: "https://cdn.ogdynamic.com/r/01N…", updated_at: "…", … }

// https://cdn.ogdynamic.com/r/01N…                       → default (desktop, crawlers, weekends)
// https://cdn.ogdynamic.com/r/01N…?campaign=spring       → the slideshow (GIF)
// https://cdn.ogdynamic.com/r/01N…?campaign=spring&headline=Hi
//                                                        → same slideshow, headline overridden if a frame declares it

update_rule_set { id: "01N…", updated_at: "<stamp from get_rule_set>",
  name: "Spring campaign", timezone: "Europe/London",
  rules: [ /* the full list — resend a stored rule id to keep that rule */ ],
  default_target: { type: "canvas", id: "01J…" } }
```

## Pre-flight QA

- **Every target still exists and is yours** — a deleted target loses its rule and falls through to the next rule/default. Keep private material out: `/r/{id}` does not enforce target privacy.
- **A default is set** unless non-matching requests should get the transparent 1×1 fallback.
- **Priority is order** — narrow rules first; a rule with `conditions: []` holds for everyone and swallows every rule after it.
- **Timezone** — check the zone and test around a time/day boundary.
- **Device rules miss crawlers** — bots read as `unknown`; make sure the default (or an `unknown` rule) is what link previews should see.
- **Round-trip the read** — after a conflict from `update_rule_set`, re-read with `get_rule_set` and rebuild on the fresh configuration; kept rule ids survive, new ones get minted.
- **Look at each answer** — one request per rule plus the default, with the `?params` you expect; check that a shared param also overrides the target's dynamic layer as intended, and use `config[format]`/`_format` for output format.
