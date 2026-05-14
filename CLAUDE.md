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
