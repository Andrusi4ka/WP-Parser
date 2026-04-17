# WP-Parser

<img src="./assets/logo.png" style="width:150px; height:150px;">

## Plugin Description

`WP-Parser` is a WordPress plugin for parsing external pages using CSS selectors and then displaying the result via shortcode.

The plugin allows you to:

- create separate parsing versions;
- define a source page URL for each version individually;
- manually create tokens via `Token builder`;
- automatically find token candidates via `Auto parse page`;
- build the final HTML using a template with `{{token_name}}` placeholders;
- cache the parsing result;
- automatically refresh the cache via `WP-Cron`;
- display the result on the site via shortcode `[parser_block id="ID"]`.

## Screenshot Placeholders

### Screenshot 1. List of all parsings

![screen](./assets/Screenshot%202026-03-19%20115109.png)

### Screenshot 2. Parsing create/edit form

![screen](./assets/Screenshot%202026-03-19%2011510455.png)

### Screenshot 3. Token builder

![screen](./assets/Screenshot%202026-03-19%201151057.png)

### Screenshot 4. Auto parse page and Found tokens

![screen](./assets/Screenshot%202026-03-19%20115104557552.png)

### Screenshot 5. Settings page

![screen](./assets/Screenshot%202026-03-19%20115620.png)

## General Workflow

1. The user creates a parsing record in the admin panel.
2. The record includes:
   - title;
   - source page URL;
   - record enabled status;
   - auto-parse interval;
   - tokens;
   - HTML template;
   - collection configuration if needed.
3. When the record is saved:
   - data is normalized;
   - validation is performed;
   - the record is created or updated in the database;
   - the cached parsing result is recalculated immediately.
4. On the frontend, the shortcode only uses the active record and returns the already cached result.
5. In the background, `WP-Cron` periodically checks whether it is time to refresh the cache for a specific version.

## Plugin Structure

### Entry Point

File:

- `wp-parser-plugin.php`

It:

- sets the plugin version;
- defines path and URL constants;
- loads the main modules;
- registers the `activation hook`;
- registers the `deactivation hook`;
- loads the translation text domain.

### Main Modules

- `includes/admin-menu.php`  
  Admin menu, form handling, AJAX endpoints, CSS/JS loading.

- `includes/versions.php`  
  Creating and updating the database structure.

- `includes/shortcode.php`  
  Registers the `[parser_block]` shortcode.

- `includes/parser.php`  
  Entry point for parser modules.

- `includes/parser/dom.php`  
  HTML fetching over HTTP, DOM/XPath, CSS selector to XPath conversion, value extraction, link handling.

- `includes/parser/render.php`  
  Token normalization, token rendering, collection rendering, final HTML generation.

- `includes/parser/discovery.php`  
  Automatic discovery of token candidates on the source page.

- `includes/parser/cache.php`  
  Auto-parsing, `WP-Cron`, result caching, cache refresh timing checks.

- `includes/i18n.php`  
  Multilingual support and translation dictionaries.

- `uninstall.php`  
  Full plugin data cleanup on uninstall.

## Admin Interface

### Menu Items

The plugin menu currently contains:

- `All parsings`
- `Settings`

The `Info` submenu has been removed from the menu and is no longer used as an active page.

### `All parsings` Page

This page allows you to:

- view the list of saved records;
- create a new record;
- edit a record;
- enable/disable a record;
- delete a record;
- copy the shortcode.

### Parsing Create / Edit Page

Main form fields:

- `enabled`
- `title`
- `source_url`
- `autoparse_interval`
- `parser_mode`
- `tokens`
- `collection_config`
- `html_block`

#### Token builder

In `Token builder`, the user specifies:

- `Token name`
- `CSS selector`
- `Description`
- `Save mode`
- `Attribute name`

Supported token modes:

- `html`
- `text`
- `attribute`
- `link_list`

#### Auto parse page

The automatic mode allows you to:

- scan the page;
- view `Found tokens`;
- search through the discovered results;
- add discovered tokens to the local list;
- edit discovered tokens before saving.

### `Settings` Page

Currently the settings page contains:

- admin language selection `parser_language`;
- an informational usage block;
- a footer block with the plugin version;
- the `Relevant` logo with an external link.

## Database

### Are New Tables Created

Yes. The plugin creates one service table:

- `{prefix}parser_versions`

Example:

- `wp_parser_versions`

The table is created via `dbDelta()` in `parser_plugin_install()`.

### `{prefix}parser_versions` Table Schema

- `id` — `INT`, primary key, auto increment
- `title` — `VARCHAR(255)`, parsing version title
- `source_url` — `TEXT`, source page URL
- `enabled` — `TINYINT(1)`, whether the record is active
- `autoparse_interval` — `INT`, auto-parse interval in minutes
- `parser_mode` — `VARCHAR(20)`, parsing mode
- `tokens` — `LONGTEXT`, JSON with the token list
- `collection_config` — `LONGTEXT`, JSON with the collection configuration
- `html_block` — `LONGTEXT`, HTML template or selector block
- `cached_output` — `LONGTEXT`, cached rendered result
- `last_parsed_at` — `DATETIME`, when the cache was last updated
- `created` — `DATETIME`, record creation date

### Which Fields Are Actually Used

#### For regular single mode

- `title`
- `source_url`
- `enabled`
- `autoparse_interval`
- `parser_mode`
- `tokens`
- `html_block`
- `cached_output`
- `last_parsed_at`

#### For collection mode

- `title`
- `source_url`
- `enabled`
- `autoparse_interval`
- `parser_mode`
- `collection_config`
- `cached_output`
- `last_parsed_at`

#### Service fields

- `id`
- `created`

## WordPress Options

The plugin uses the following options:

- `parser_language` — admin language
- `parser_plugin_db_version` — database schema version
- `parser_source_url` — legacy/fallback option for old records

### Why `parser_source_url` Is Needed

This is a legacy global source URL. The main `source_url` is now stored in the table separately for each version. The option is kept as a fallback for old scenarios and for migration purposes.

## Save Logic and CRUD

### Creating / Updating a Record

Key functions:

- `parser_plugin_build_version_data()`
- `parser_plugin_validate_version_data()`
- `parser_plugin_save_version_record()`

What happens:

1. Input data is cleaned and normalized.
2. `parser_mode` is converted to either `single` or `collection`.
3. `autoparse_interval` is checked against a whitelist of allowed values.
4. `tokens` are normalized into a single JSON format.
5. `collection_config` is normalized separately.
6. After `insert` or `update`, `parser_refresh_version_cache()` is called immediately.

### Enabling / Disabling a Record

Key function:

- `parser_plugin_update_enabled_status()`

It changes the following field:

- `enabled`

### Deleting a Record

Key function:

- `parser_plugin_delete_version_record()`

It deletes one record from the `{prefix}parser_versions` table.

## Parsing and Rendering

### Main Functions

- `parser_fetch_source_html()`
- `parser_create_dom_document()`
- `parser_find_nodes_by_selector()`
- `parser_extract_token_value()`
- `parser_extract_token_value_from_source()`
- `parser_extract_token_value_from_node()`
- `parser_render_tokens()`
- `parser_render_collection()`
- `parser_generate_version_output()`

### How Single Mode Works

1. The plugin loads the HTML of the source page.
2. For each token, it finds the value using a CSS selector.
3. Values are collected depending on `output_mode`.
4. The values are inserted into `html_block` via `{{token_name}}`.
5. The final HTML is saved to `cached_output`.

### How Collection Mode Works

1. `item_selector` is used to find repeated elements.
2. For each element, fields from `collection_config.fields` are rendered.
3. `item_template` is built.
4. All elements can be wrapped in `wrapper_template`.

### Supported Extraction Modes

- `html` — element inner HTML
- `text` — element text
- `attribute` — value of the `src`, `href`, `alt`, `title`, `data-*` attribute
- `link_list` — ready-made HTML list of links

### Supported CSS Selectors

Support is implemented via a custom CSS → XPath converter.

Supported:

- `.class`
- `#id`
- `tag`
- `tag.class`
- `[attr]`
- `[attr=value]`
- descendant selectors
- direct child selector `>`
- `:first-child`
- `:last-child`
- `:nth-child(n)`

Not supported:

- comma-separated selectors `,`
- sibling selectors `+`
- sibling selectors `~`

## Automatic Token Discovery

Key functions:

- `parser_discover_auto_tokens()`
- `parser_build_node_selector()`
- `parser_describe_auto_node()`

Auto-scanning attempts to find:

- headings `h1`, `h2`, `h3`
- `nav`
- lists `ul`, `ol`
- images `img[src]`
- links `a[href]`
- semantic blocks `header`, `main`, `footer`, `article`, `section`

For each candidate, the following are generated:

- `name`
- `description`
- `selector`
- `output_mode`
- `attribute_name`
- `value`
- `type`

## Shortcode

Usage:

```text
[parser_block id="123"]
```

Key functions:

- `parser_render()`
- `parser_get_version_output()`

Logic:

1. The shortcode accepts `id`.
2. Only the active record with `enabled = 1` is fetched from the database.
3. If the record is found, `cached_output` is returned.
4. If the cache has not yet been built, `parser_refresh_version_cache()` is called.

## Caching and Auto-Parsing

Key functions:

- `parser_plugin_autoparse_interval_options()`
- `parser_plugin_normalize_autoparse_interval()`
- `parser_plugin_register_autoparse_schedule()`
- `parser_plugin_schedule_autoparse_event()`
- `parser_plugin_run_autoparse()`
- `parser_refresh_version_cache()`
- `parser_version_cache_is_due()`
- `parser_plugin_clear_autoparse_event()`

### Available Intervals

- `Disable`
- `30 minutes`
- `1 hour`
- `3 hours`
- `6 hours`
- `12 hours`
- `24 hours`

### How Cron Works

1. The plugin registers its own schedule `parser_every_30_minutes`.
2. The scheduler launches the `parser_plugin_autoparse_event` event.
3. On each run, all active records are fetched.
4. For each record, it checks:
   - whether it is active;
   - whether it has `source_url`;
   - whether auto-parsing is enabled;
   - whether it is time to refresh the cache.
5. If the time has come, `parser_refresh_version_cache()` is called.

### Important Limitation

Because `WP-Cron` is used, execution timing depends on whether the site receives traffic.

## AJAX Functions

### Token Preview

Function:

- `parser_plugin_preview_token()`

Purpose:

- verify the selector;
- preview the token result before saving the entire version;
- support `attribute` and collection preview.

### Page Scanning

Function:

- `parser_plugin_scan_page()`

Purpose:

- find automatic token candidates;
- return them in the `Found tokens` block.

## Multilingual Support

Key functions:

- `parser_plugin_allowed_languages()`
- `parser_plugin_current_language()`
- `parser_plugin_locale_to_language()`
- `parser_plugin_translations()`
- `parser_plugin_translate_text()`
- `parser_plugin_translate_headers()`

Supported languages:

- `en`
- `nb`
- `uk`

## What Gets Created, Updated, and Deleted

### Created

- table `{prefix}parser_versions`
- cron schedule `parser_every_30_minutes`
- cron hook `parser_plugin_autoparse_event`

### Updated

- records in the `{prefix}parser_versions` table
- `cached_output` field
- `last_parsed_at` field
- `parser_plugin_db_version` option
- `parser_language` option

### Deleted on Plugin Uninstall

File:

- `uninstall.php`

When the plugin is fully removed, the following are deleted:

- table `{prefix}parser_versions`
- `parser_language` option
- `parser_plugin_db_version` option
- `parser_source_url` option
- cron hook `parser_plugin_autoparse_event`

### What Is Not Deleted on Regular Deactivation

On deactivation:

- the table is not deleted;
- records are not deleted;
- options are not deleted;
- only the cron hook is cleared via `parser_plugin_clear_autoparse_event()`.

## Tests

Basic smoke tests were added to the project:

- `tests/bootstrap.php`
- `tests/smoke.php`

They cover:

- record creation;
- record update;
- `enabled` toggling;
- shortcode output;
- cache refresh via cron;
- a scenario with auto-parsing disabled;
- record deletion.

## Current Technical Notes

- Parsing works via `wp_remote_get()` and DOM/XPath.
- `source_url` is stored per specific version, not globally.
- The frontend returns the result from cache rather than re-parsing it on every render.
- This `README` describes the current architecture after splitting `includes/parser.php` into modules and splitting the old `assets/editor.js` into separate JS files.

## Quick Usage Scenario

1. Go to `All parsings`.
2. Create a new record.
3. Enable it via `Enabled`.
4. Specify `Title` and `Source page URL`.
5. Select the `Auto parse interval`.
6. Create tokens manually or via `Auto parse page`.
7. Fill in `Custom HTML structure`.
8. Save the record.
9. Copy the shortcode from the list.
10. Insert the shortcode into a WordPress page or post.
