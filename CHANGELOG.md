# Changelog

## 1.6.1 — 2026-12-02
- Fix (WPML): expired posts could still show in sliders and post lists on other languages (e.g. /th/), most often when the post or the expiry category has no translation and WPML shows the original as a fallback. Hiding now excludes the posts by ID, read straight from the database in every language, so WPML's term-ID mapping no longer cancels it. The list refreshes itself whenever a post's categories change.

## 1.6.0 — 2026-12-02
- "Move to category": new option (on by default) to hide that category's posts from every list on the site — sliders, post grids/loops, the blog, archives, search, widgets, RSS feeds and previous/next links. The posts stay reachable by their own link, and lists that ask for that category on purpose (its category page, or a loop filtered to it) still show them.
- Developers can bypass it for one query with `'wppe_include_expired' => true`.

## 1.5.0 — 2026-11-23
- Redirect is now set per post only (Post Expiry box on the edit screen): "No redirect", a published page, or a custom URL. The Redirect section was removed from Settings.
- Redirects are 302 (temporary). Developers can switch to 301 with the `wppe_redirect_status` filter.

## 1.4.1 — 2026-11-23
- Removed the "Last updated" text from the plugin's row on the Plugins page.

## 1.4.0 — 2026-11-23
- Redirect target is now picked from a list of published pages (Settings and the Post Expiry box). "Custom URL…" is still available for any other address.
- Per post: "Default" (use Settings), a page, "No redirect", or a custom URL.
- With WPML, visitors go to the translation of the chosen page in their language.

## 1.3.1 — 2026-11-23
- Fix: with redirect off, the old address of a drafted/trashed post now shows the 404 page (with the `post-expired` body class) instead of WordPress guessing a similar post such as "…-2".

## 1.3.0 — 2026-11-23
- Redirect after expiry: send visitors of expired posts to a page of your choice (default in Settings, or a per-post URL in the Post Expiry box). Works together with Draft / Private / Trash / Move to category, including at the old address of drafted or trashed posts. 301 or 302; WPML sends visitors to the page in their language.
- `post-expired` body class on expired posts' pages (added live by the countdown time, also on cached pages).
- New filter `wppe_redirect_url` to change the target in code.
## 1.2.0 — 2026-11-18
- Updates from GitHub: new releases show "Update now" on the Plugins page.
- "Check for updates" link under the plugin name.

## 1.1.0 — 2026-11-18
- Live countdown: `[wppe_countdown]` shortcode and optional automatic display before/after content.
- Countdown label and expired message editable in Settings, translatable with WPML String Translation.

## 1.0.1 — 2026-11-18
- Fix: Quick Edit no longer clears an expiry date when the Expires field was left untouched.

## 1.0.0 — 2026-11-18
- First release: expiry date & time per post (edit screen, "Expires" column, Quick Edit).
- After expiry: Draft, Private, Trash, or move to a category (removing all others).
- Choose post types, WPML translations follow the original (yes/no), check every 5/15/60 minutes.
