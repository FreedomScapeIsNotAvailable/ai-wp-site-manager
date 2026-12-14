# Changelog

## 1.21.2
- The recording also notes whether a request carried any cookie and whether it was an XHR/PJAX request; perf/report adds `shop_filter_requests`: shop filter/sort requests (filter_, stock_status, per_page, ...) split by original or translated, bot class, context, status and cookie. Switch recording on again after the update so the new fields are written.

## 1.21.1
- perf/status raises the memory limit the way wp-admin does and takes ?sections=php,server,wordpress,cron,action_scheduler,autoload,largest_tables,recording (default all), so a part that runs out of memory on one site can be isolated; the answer includes memory before and peak.

## 1.21.0
- Performance status: GET ai-wp/v1/perf/status reports PHP version, memory and time limits, OPcache state (hit rate, memory, full), object cache, page cache drop-in, WP-Cron (late events and their hooks), WooCommerce Action Scheduler queue (by status, late pending), autoloaded options (size and the 15 largest), the 15 largest database tables, server load and the GTranslate sub-directory add-on.
- Timed performance recording: POST ai-wp/v1/perf/recording {enabled, hours 1..72, reset} writes a must-use plugin that records one line per PHP request (duration, time to plugins_loaded / init / wp_loaded / template_redirect, peak memory, query count, outgoing HTTP calls with host and duration, plugin files slower than 2 ms to load, request type, bot class, GTranslate origin fetch, logged in or not) into the plugin's private folder, up to 30 MB, and removes itself at the deadline. No IP address, user agent or query value is stored, only query parameter names. GET ai-wp/v1/perf/report?hours=24 aggregates it: percentiles, per hour, per request type, per bot, per GTranslate language, slowest paths, query parameter names, outgoing HTTP hosts, average plugin load cost.
- Access log summary: GET ai-wp/v1/perf/access?hours=24&mb=30 reads the end of the server access log (cPanel access-logs, read-only) and aggregates it: status codes, per hour (pages, bots, translated, 5xx), 5xx per minute, pages per language prefix and per bot, top pages, query parameter names and top networks (IPv4 /24, IPv6 /48). It shows what never reaches PHP: account-limit 503s, page-cache hits and GTranslate's proxy requests.
- All perf routes need manage_options and the managing-server address.

## 1.20.0
- Users review: GET ai-wp/v1/users?role=&page=&per_page= (default every role except subscriber and customer, 100 a page, max 200) lists each user with roles, capabilities beyond the role, posts, last login (date and address, recorded from this version on), active login sessions (address, browser, expiry) and application passwords (name, last used, last address, whether it is the managing server's). Flags: hidden_from_user_list (in the users table but not returned by WordPress's user queries, a common malware trick), new_admin (last 30 days), admin_rights_without_admin_role, extra_capabilities, generic_login, random_login, admin_without_activity. The summary gives the users table count, counts per role, the hidden ids and the active administrators.
- POST ai-wp/v1/users/<id>/suspend {login}: saves the user's capabilities, removes them, ends every login session, deletes the user's application passwords and blocks future logins; POST users/<id>/unsuspend {login} gives the capabilities back. POST users/<id>/delete {login, reassign} deletes the user and gives their content to reassign. The login must match the id; the calling user, the owner of a claimed managing password and the last active administrator are refused (409). Every suspend, unsuspend and delete sends the security alert e-mail. Managing-server address only, single sites only.

## 1.19.0
- Permalinks: GET ai-wp/v1/permalinks reports the permalink structure, category base, tag base, whether the server rewrites URLs and .htaccess is writable, and three sample post links. POST ai-wp/v1/permalinks {structure, category_base?, tag_base?} changes them the way Settings -> Permalinks does (rewrite rules flushed, .htaccess rewritten where WordPress manages it, LiteSpeed cache purged). The structure must start with /, contain %postname% or %post_id% and use only known tags; Plain is refused. Afterwards the home page, /wp-json/ and the new links of the 10 most recent posts are checked, and the old setting is put back (409) if something that answered before fails now. Each post's old link is checked for a 301 to the new one; links without it are listed in redirects_missing. Managing-server address only, single sites only.

## 1.18.1
- Files and HTTPS routes keep working when the WordPress file editor is switched off (DISALLOW_FILE_EDIT, also set by Solid / Kadence / iThemes Security's "Disable File Editor"): from the managing server's addresses they then need manage_options instead of edit_plugins / edit_themes. The wp-admin file editor stays off; DISALLOW_FILE_MODS still blocks the routes.

## 1.18.0
- HTTPS switch: GET ai-wp/v1/https reports the site and WordPress addresses, whether HTTPS works (WordPress's own detection), whether WP_HOME / WP_SITEURL are fixed in wp-config.php and whether the http -> https redirect is in place. POST ai-wp/v1/https {redirect?} moves both addresses to https with core's wp_update_urls_to_https() (the Site Health button; old http links in content are rewritten by core when shown), checks the home page and /wp-json/ and puts the old addresses back if they stop answering. With redirect: true it also adds a marked http -> https 301 block at the top of the root .htaccess (/.well-known/ left on http for certificate renewals, X-Forwarded-Proto respected), with the same backup, check and roll-back as files/patch. Managing-server address only; 409 when HTTPS does not answer yet or the addresses are fixed in wp-config.php.

## 1.17.1
- XML-RPC stays on only when the site is actually connected to Jetpack (WordPress.com site id and site token saved), not when the Jetpack connection code is merely present: WooCommerce ships that code on every shop, so 1.17.0 left XML-RPC on for every WooCommerce site.

## 1.17.0
- Files: GET ai-wp/v1/files?path=, POST files/patch {path, expect, replacements}, files/delete, files/restore {path, saved?} for existing theme, plugin and must-use plugin files (php, css, js, json, txt, html), the root .htaccess and a root index.html; this plugin's own files are refused. Managing-server address only, sha256 check against the version that was read, PHP parsed before saving, last 5 versions kept as backups (any of them can be restored), and an automatic roll-back when the home page or /wp-json/ stops answering after the change.
- Rescue mode: a must-use plugin lets one REST request from the managing server, carrying the rescue key (POST rescue/key), load WordPress without the other plugins and the theme's functions.php, so a plugin or theme that breaks every request can still be switched off. Settings switch.
- Managing-server lock: application passwords claimed by the managing server (POST security/claim) are accepted only from its addresses (report-only first, POST security {mode}). Other application passwords are not affected.
- Visitors no longer see login slugs: REST user list and slug/search lookups, ?author=N is a 404 on sites with pretty permalinks, no users sitemap, no oEmbed author_url. XML-RPC is off unless the Jetpack connection uses it.
- E-mail alert to the site address and alerts@reallife.solutions when an administrator is added, a super admin is granted or an application password is created (at most 10 an hour).

## 1.16.0
- Bulk user cleanup: GET ai-wp/v1/users/role-count?role=subscriber and POST ai-wp/v1/users/delete-by-role {role, expect_count, reassign, limit 1..500, default 200} delete the users of one role in batches (e.g. subscribers imported years ago), giving their content to the reassign user. Administrators, users who can manage options and the calling user are never deleted; the administrator role is refused; expect_count must equal the live count (409 otherwise, nothing deleted). Needs manage_options and delete_users; single sites only. Built because the core batch endpoint is blocked by some server firewalls.

## 1.15.0
- GET/POST ai-wp/v1/seo-meta/&lt;id&gt;: read and set the SEO title, meta description, canonical URL and noindex of one post or page, for Yoast SEO or Rank Math (whichever is active). Only the fields sent are changed, an empty string clears a field, noindex null returns to the site default. Yoast's indexable is rebuilt at once, so the new description is served without re-saving the page; the page cache of that post is purged. Needs edit_post on that post; 409 when no SEO plugin is active.

## 1.14.0
- Security keys: GET ai-wp/v1/salts reports whether the eight AUTH/SECURE_AUTH/LOGGED_IN/NONCE KEY and SALT constants are plain define() lines in wp-config.php (never their values) and when they were last rotated; POST ai-wp/v1/salts/rotate replaces them with new 64-character random values, and Settings -> AI Site Manager has a "Rotate security keys" button. Every user is logged out; application passwords keep working.
- Safe by refusal: a key that is missing, defined twice or loaded from somewhere else stops the rotation with nothing written. The new file is checked to parse, written to a 0600 temp file next to wp-config.php with the original permissions and renamed over it; opcache is invalidated and the LiteSpeed cache purged. No copy of wp-config.php is stored. Needs manage_options (manage_network_options on multisite).

## 1.13.0
- Includes from forms.bocp.eu (AIWP_INCLUDE_LIVE_HOSTS) are fetched fresh on every page view and the page is marked no-cache for LiteSpeed: a BOCP form carries a validation key that changes when the form is saved, so a cached copy failed on submit. The last good copy is still used if forms.bocp.eu does not answer. Other includes keep the 5-minute cache.

## 1.12.0
- {INCLUDE:} may also fetch from forms.bocp.eu, so a BOCP form's embed.html fragment (form only, scoped CSS) can be placed directly in a page instead of an iframe.
- Include cache lowered from 10 to 5 minutes (AIWP_INCLUDE_TTL 300; LiteSpeed's page TTL follows it on pages with an include).

## 1.11.0
- GET/POST ai-wp/v1/stub-shortcodes {names: []}: a list of leftover shortcode names (from removed plugins) that are registered as empty shortcodes, so they render as nothing instead of raw "[name]" text. A name already registered by an active plugin is left alone (GET reports it as registered_by_other_plugin). Names: letters, digits, _ and -, at most 50; the list replaces the previous one. Needs manage_options; removed on uninstall.

## 1.10.0
- GET ai-wp/v1/logs and GET ai-wp/v1/logs/&lt;key&gt;?kb=128: list and read the site's error logs (debug, aiwp, php, php-admin, php-ini) by fixed key; paths are resolved on the server and must stay inside the site. Reads return the last N KB (max 1024) from a line boundary, with passwords, tokens, keys and Authorization values masked.
- POST ai-wp/v1/logs/&lt;key&gt;/clear {expect: "size:mtime"}: empties a log in place, refuses with 409 if it changed since it was read, and keeps the last 256 KB in the option aiwp_log_prev_&lt;key&gt;.
- GET/POST ai-wp/v1/error-logging {enabled, hours}: timed PHP error logging (1 to 168 hours, default 24) through a must-use plugin that removes itself at the deadline, without editing wp-config.php. Logs go to a randomly named file outside the web root when possible (else wp-content/aiwp-logs with deny rules), stop at 5 MB, and leave WP_DEBUG_LOG alone when it is already on. Deactivating or uninstalling the plugin removes the switch.
- On multisite these routes need manage_network_options (the logs and the switch are network-wide); elsewhere manage_options.

## 1.9.0
- GET/POST ai-wp/v1/custom-css: read and replace a theme's Additional CSS (the Customizer's custom_css post), also for an installed theme that is not active yet. Lets a site recolour the shared BOCP theme without a child theme, and the CSS survives theme updates. Needs edit_css; CSS containing "<" is refused.

## 1.8.0
- GET/POST ai-wp/v1/auto-updates: read and switch WordPress's automatic updates for plugins, themes and core ("all", "none" or per item; core "all", "minor" or "off"), the same options as the Plugins, Themes and Updates screens. The reply also reports constants or filters that would block them.

## 1.7.1
- Security: content includes no longer expand inside a request made by an include (a page including itself could exhaust the server), are limited to 5 per page, follow no redirects, need HTTPS and are capped at 2 MB. HTML from authors without unfiltered_html goes through wp_kses_post, so an Author can no longer use an include to run a script on the site; the permanent last-good copy is kept only for trusted authors.
- Security: install-package accepts only exact release zips (raw.githubusercontent.com, FreedomScapeIsNotAvailable/wp-theme-bocp or ai-wp-site-manager, main/dist/..., .zip); ".." segments, other accounts, query strings and ports are refused (filter ai_wp_package_allowed).
- Security: the release manifest carries a sha256 of the zip, and the update is refused when the downloaded zip does not match.

## 1.7.0
- Content includes may read from the team's own sites (bocp.ro, cloudsales.ro; filter ai_wp_include_hosts), so one price script can feed several sites.

## 1.6.1
- GET/POST ai-wp/v1/theme-mods: read and set the active theme's Customizer settings (logo, colours, header buttons) remotely, so a theme switch can be completed in one go.

## 1.6.0
- POST themes/install-package and plugins/install-package: install or replace a theme/plugin from a zip under the team release location on GitHub (other URLs are refused). Lets the connector put the BOCP theme on a new site without a manual upload.

## 1.5.1
- The updates endpoint fires the ai_wp_before_update_check action so self-updating themes (e.g. the BOCP theme) refresh their release manifest immediately.

## 1.5.0
- 301 redirects: `/old/ -> /new/` lines in Settings -> AI Site Manager and at ai-wp/v1/redirects. Needed for renamed or removed pages, which WordPress core never redirects by itself.

## 1.4.0
- Settings page: list, create and revoke the current administrator's application passwords inside WordPress, for hosts whose firewall blocks /wp-json/wp/v2/users/.

## 1.3.2
- Enables WordPress automatic updates for this plugin on first run (can be switched off on the Plugins page).

## 1.3.1
- The updates endpoint always performs a real check instead of reusing WordPress's 12-hour cached result.

## 1.3.0
- Settings -> AI Site Manager: edit the physical llms.txt and robots.txt in the web root, with previous-version restore and a warning for site-wide Disallow rules.
- REST: GET/POST ai-wp/v1/rootfiles/<name> and POST .../restore (Administrators).

## 1.2.1
- Purge LiteSpeed cache also when the plugin is re-uploaded as a zip over an existing copy.

## 1.2.0
- Content includes: `{INCLUDE:/path/}` in a post or page is replaced with the HTML that same-site URL returns, cached 10 minutes, last good copy kept as fallback. LiteSpeed page TTL is lowered to match.

## 1.1.1
- Send no-cache headers on all ai-wp/v1 responses so page caches (LiteSpeed, CDNs) never serve them publicly.
- Purge LiteSpeed cache after the plugin updates or activates.
- The updates endpoint always re-reads the release manifest, so new releases show up immediately.

## 1.1.0
- Self-update from this repository via the WordPress Update URI mechanism.
- Installable as a normal plugin (zip upload) as well as a must-use plugin.

## 1.0.0
- REST endpoints under ai-wp/v1: list updates, update plugin, update theme, install/activate/delete theme.
