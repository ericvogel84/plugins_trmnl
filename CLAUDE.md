# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A reference collection of open-source TRMNL native plugin implementations. The code is **not a standalone runnable application** — it lives inside the TRMNL Rails monorepo. Files here are meant to be read for transparency and used as templates; they depend on Rails, the `Base` plugin class, credentials, helpers, and other infrastructure that exist only in the host app.

## Plugin architecture

Each plugin follows a strict three-layer structure:

### 1. Ruby class (`<plugin_name>.rb`)

```ruby
module Plugins
  class PluginName < Base
    def locals
      { key: value, ... }
    end

    private

    def value
      # fetch and transform data
    end
  end
end
```

- `Base` provides `settings`, `user`, `plugin_setting`, `fetch`, `post`, `handle_erroring_state`, `refresh_in_24hr`, and HTTP helpers.
- `settings['key']` accesses the user-configured plugin settings (may be `settings.dig('nested', 'key')` for OAuth credentials).
- `user` exposes `user.tz`, `user.datetime_now`, `user.datetime_now.to_date`, etc.
- `Rails.application.credentials.plugins[:service_name]` holds API keys and OAuth secrets.
- `Rails.cache.fetch` is used for short-lived caching (e.g. 15-minute stock prices).
- The **only public interface** is `locals` — it returns a hash that drives ERB rendering.

### 2. Views (`views/`)

ERB templates that receive the `locals` hash as template variables. Standard layout sizes:

| File | Screen size |
|------|-------------|
| `full.html.erb` | Full screen |
| `half_horizontal.html.erb` | Half horizontal |
| `half_vertical.html.erb` | Half vertical |
| `quadrant.html.erb` | Quarter screen |

Files prefixed with `_` are partials (e.g. `_common.html.erb`, `_title_bar.html.erb`) and are rendered via ERB `<%= render ... %>`. The `title_bar` partial uses `Rails.application.credentials.base_url` for asset paths.

### 3. Previews (`previews/`)

Static BMP or PNG screenshots of each layout size, used to preview the plugin in the TRMNL UI. Named after their layout (e.g. `full.bmp`, `half_verticalview.bmp`).

## OAuth plugins

Plugins that require OAuth (Google Calendar, Google Analytics, Todoist, Withings, etc.) add class-level methods:

```ruby
class << self
  def redirect_url   # builds the OAuth authorization URL
  def fetch_access_token(code)  # exchanges code for token
end
```

Token refresh is handled inline via `rescue AuthorizationError → refresh! → retry`. Refreshed credentials are written back to `plugin_setting.encrypted_settings`.

## Helpers and shared code

Shared logic is extracted into modules under `lib/<plugin>/helpers/` or `lib/<plugin>/helpers.rb` and included into the plugin class:

```ruby
class GoogleCalendar < Base
  include Calendar::Helper
```

Standalone helper methods (e.g. `git_commit_grayscale`) are defined at the top level inside the plugin file and called directly from views.

## Form fields (`form_fields.yaml`)

Some plugins define their settings UI declaratively in `form_fields.yaml`. Field types include `select`, `xhrSelect` (dynamic dropdown populated via XHR), plain text, and others. The `keyname` maps directly to the `settings['keyname']` accessed in the Ruby class.

## Adding a new plugin

1. Create `lib/<plugin_name>/` with:
   - `<plugin_name>.rb` — class inside `module Plugins` inheriting `Base`, implementing `locals`
   - `views/full.html.erb` (plus other sizes as needed)
   - `previews/` — BMP/PNG screenshots of each view
2. `locals` must return a flat or shallow hash; deeply nested data should be pre-processed in private methods.
3. Use `settings['key']` for all user-provided configuration.
4. For plugins that are UI-only demos (no live API), hardcode sample data directly in `locals` (see `route_planner.rb` for an example).

## Community plugin format

Standalone community plugins documented as `.md` files (see `lib/usa_college_football_rankings.md`) use Liquid templating (`{{ }}` / `{% %}`) rather than ERB — these are Private Plugin markups, not Ruby classes, and live outside the native plugin system.

---

## TRMNL Framework 3.1 — HTML/View reference

TRMNL renders plugins as server-side HTML displayed on e-paper screens (800×480 default, 1-bit B&W, slow full-refresh). Every framework decision flows from those constraints: no animations, no hover states, gray "shades" are dither patterns, pixel alignment matters.

Full docs: `https://trmnl.com/framework/docs/3.1/{slug}` (each page has a `.md` export at the same path with `.md` appended).

### Structural hierarchy

Two delivery modes exist:

**Platform (trmnl.com hosting):** provide only `<div class="layout">…</div>` + optional `<div class="title_bar">…</div>`. The platform wraps it in `screen` and `view`.

**Custom stack / local dev:** write the full tree:

```html
<div class="screen">
  <div class="view view--full">
    <div class="layout">
      <!-- content -->
    </div>
    <div class="title_bar">
      <img class="image" src="…icon.svg" />
      <span class="title">Plugin Name</span>
      <span class="instance">Instance Label</span>
    </div>
  </div>
</div>
```

**Hard rules:** exactly one `layout` per `view`; non-`full` views must live inside a `mashup`; don't nest foundation classes inside non-foundation elements.

### View size modifiers

| Class | Slot |
|---|---|
| `view--full` | Single plugin, full screen |
| `view--half_vertical` | Left or right half |
| `view--half_horizontal` | Top or bottom half |
| `view--quadrant` | One quarter (2×2) |

### Mashup modifiers (multi-plugin screens)

`mashup--1Lx1R`, `mashup--1Tx1B`, `mashup--2x2`, `mashup--1Lx2R`, `mashup--2Lx1R`, `mashup--2Tx1B`, `mashup--1Tx2B`

### Screen modifiers

`screen--portrait`, `screen--no-bleed`, `screen--dark-mode`, `screen--backdrop`, `screen--og` (800×480), `screen--v2` (1040×780), `screen--1bit/2bit/4bit`, `screen--fonts-classic` (use Framework 3.0 font bundle)

### Layout modifiers

Direction: `layout--row`, `layout--col`
Alignment: `layout--left/right/center-x`, `layout--top/bottom/center-y`, `layout--center`, `layout--stretch[-x|-y]`

### Color system

**Grayscale — 14 steps:** `gray-10` (near-white) through `gray-75` (near-black) in steps of 5. On 1-bit displays each step is a unique dither pattern.

**Chromatic hues:** `red`, `orange`, `yellow`, `green`, `cyan`, `blue`, `purple`, `magenta`, `pink`, `brown` — each with lightness steps `-10` through `-75`.

**Semantic roles:** `primary`, `success`, `warning`, `error`

**Applying color:**

| Utility | Pattern | Example |
|---|---|---|
| Background | `bg--{token}` | `bg--gray-30`, `bg--blue-50`, `bg--success` |
| Text | `text--{token}` | `text--gray-75`, `text--error` |
| Border | `border--{token}` | `border--gray-50` |
| Label variant | `label--{role}` | `label--success`, `label--warning` |

Dark mode: add `screen--dark-mode` — grayscale inverts (10↔75), chromatic mirrors lightness.

### Typography elements

Use these instead of generic `<h1>`/`<p>`:

```html
<span class="title">Heading</span>
<span class="title title--small">Subhead</span>

<span class="value">72°F</span>               <!-- big dashboard number -->
<span class="value value--large">128</span>

<span class="label">Tag</span>
<span class="label label--filled">Badge</span>
<span class="label label--success">OK</span>   <!-- success/warning/error/primary -->

<span class="description">Caption text</span>

<div class="divider"></div>
<div class="divider divider--vertical"></div>
```

### Components

**Item** — the list-row building block (calendar, todos, news):

```html
<div class="item">
  <div class="meta"><img class="image" src="…" /></div>
  <div class="content">
    <span class="title title--small">Standup</span>
    <span class="description">10 min</span>
  </div>
  <div class="value">9:00am</div>
</div>
```

**Table** — pixel-aligned, dithered headers, automatic row striping:

```html
<table class="table">
  <thead><tr><th>Time</th><th>Event</th></tr></thead>
  <tbody>
    <tr><td>9:00</td><td>Standup</td></tr>
  </tbody>
</table>
```

**Other components:** `richtext` (prose blocks), `chart` (1-bit-safe data viz), `progress` / `progress-bar` (progress bars with bitmap fills).

**Columns** — distribute items across N columns, handles overflow automatically:

```html
<div class="columns">
  <div class="column">
    <div class="item">…</div>
  </div>
  <div class="column">
    <div class="item">…</div>
  </div>
</div>
```

### Modulations (render-time runtime)

These are behaviors the JS runtime applies at render time — not styles:

| Modulation | Purpose |
|---|---|
| Overflow | Truncate column items when count exceeds height |
| Table Overflow | Trim table rows + show "+N more" |
| Clamp (`clamp--{n}`) | Multi-line text truncation with ellipsis |
| Fit Value (`value--fit`) | Auto-resize a `value` font to fill available space |
| Format Value (`data-value-format`) | Auto-format numbers (currency, K/M suffixes, %) |
| Content Limiter | Step font size down through breakpoints until prose fits |
| Pixel Perfect | Snap text to pixel grid for crisp low-DPI rendering |

### Arrangement utilities

`flex`, `flex--row/col`, `flex--wrap`, `flex--start/center/end/between`
`gap--xs/small/medium/large/xl`
`p--{size}`, `m--{size}`, `px--{size}`, `pt--{size}` (spacing)
`w--{value}`, `h--{value}` (explicit size)
`rounded`, `rounded--small/medium/large/full`
`border`, `border--t/r/b/l`, `border--{token}`

Visibility by bit-depth: `visible--1bit`, `hidden--1bit`, `visible--4bit`, etc.

### Common plugin patterns

**Single value dashboard:**

```html
<div class="layout layout--center">
  <span class="title title--small">CO₂</span>
  <span class="value value--large value--fit">{{ ppm }}</span>
  <span class="label label--{{ status }}">{{ status_text }}</span>
</div>
```

**List plugin (calendar/todos/news):**

```html
<div class="layout layout--col">
  <div class="columns">
    <div class="column">
      {% for item in items %}
        <div class="item">
          <div class="content">
            <span class="title title--small">{{ item.title }}</span>
            <span class="description">{{ item.time }}</span>
          </div>
        </div>
      {% endfor %}
    </div>
  </div>
</div>
<div class="title_bar">…</div>
```

**Split mashup:**

```html
<div class="screen">
  <div class="mashup mashup--1Lx1R">
    <div class="view view--half_vertical">
      <div class="layout layout--center">…</div>
    </div>
    <div class="view view--half_vertical">
      <div class="layout layout--center">…</div>
    </div>
  </div>
</div>
```

### Rules when generating view HTML

1. Always start from `screen → view → layout`. On the platform, start from `<div class="layout">`.
2. Use framework elements (`title`, `value`, `label`, `description`) — not `<h1>`, `<p>`, etc.
3. Avoid raw CSS colors or sizes. If custom CSS is needed, use `var(--gray-50)` etc. rather than hex values.
4. Plan for variable-length data: use `value--fit` on numbers, `clamp` on titles, `columns` + Overflow on lists.
5. Use `.image` class on `<img>` tags so the runtime can dither them for 1-bit panels. Prefer SVG.
6. Sections in the framework docs marked ⚠️ are inferred patterns — fetch the live `.md` doc to confirm exact class names before using them.
