# MusicBrainz ToolBox - Continuity

Last reviewed: 2026-11-02
Current version: 1.0.70 - Under construction ⚠️ (pending browser verification)
Repository: `karpuzikov/userscripts`, branch `main`
Global rules: `/SOFTWARE_RULES.md`; no separate ToolBox `RULES.md` exists.

## Product, source, and distribution
- A single Tampermonkey userscript combining MusicBrainz editing helpers. Canonical executable source: `musicbrainz-tools/toolbox/MusicBrainz_ToolBox.user.js`. Native update manifest: adjacent `MusicBrainz_ToolBox.meta.js`. Root `README.md` contains the current pinned installer reference.
- Keep userscript `@name`, `@namespace`, `@downloadURL`, `@updateURL`, and grants stable. Bump `@version` for every code change; mirror version to `.meta.js`, and repin README to a verified script-containing commit. Use Tampermonkey's native update check; no custom update checker.
- Preserve all merged modules: Disc ID auto-selection, cover-art removal, external-link removal, fill dates/worldwide release events, barcode/catalog search, tracklist-versus-recording, recording data to tracks, duplicate edit checking, barcode-versus-linked-release checking, safe recording matcher, linked-provider indicators and associated editing helpers. Never merge Beatport/BPTopTracker importer features into ToolBox.
- **MusicBrainz requests never fail (user order, 2026-12-08):** a wrapper at the top of the script shadows `fetch` and `GM_xmlhttpRequest` for all code; any MusicBrainz request without an answer (network error, timeout, 429, 5xx) is retried every 1 s with no limit. Never show "failed"/"error"/"not found" for one. Do not bypass it; see `/SOFTWARE_RULES.md`.
- Browser dependencies: MusicBrainz release/editor UI and web service, Harmony, and Apple Music/Deezer/other public linked providers for applicable lookups. No separate build/install process besides Tampermonkey.
- Persistent state: Tampermonkey GM values (existing modules) and browser localStorage entries under `mb-barcode-link-checker:` for pending release edit tasks (temporary, 1-hour expiry). No local filesystem paths.

## Barcode vs linked releases checker
- Visible on MusicBrainz release-group pages by the Barcode column as "Check barcodes against links"; checks eligible Digital Media releases with barcodes and displays reviewable findings.
- Only treat provider GTIN/UPC as evidence when actually obtained from the linked provider or verified through Harmony; use `equalGtin` normalization. Reverse lookup results must confirm the barcode exactly.
- Do not silently remove unreadable/dead links; manual review is required. A lone provider mismatch may be ambiguous (possibly wrong MusicBrainz barcode) and must not force a change.
- Corrective actions: `replace-wrong-link`, `remove-duplicate-wrong-link`, `move-out`, and `move-in`. Reconcile linked URLs across releases in the same group and preserve the correct target before moving/removing a URL. Open prefilled MusicBrainz release edits for user review; do not submit edits automatically.
- Edit note contract (2026-10-08): the **cause** of removing a mismatched provider URL is the verified barcode difference, *not* the URL also existing on a different MusicBrainz release. For Deezer and any other supported provider, use `Barcode mismatch with <Provider> (MusicBrainz: <old>; <Provider>: <linked GTIN>).` with actual values from linked-page checks. Deduplicate repeated messages. Do not invent GTINs for unreadable providers. Keep other notes concise and include only the ToolBox script link as attribution; drop unrelated Harmony and Apple Music-method citations from the generated edit note. Do not add duplicate "added links" text when a replacement/move-in already accounts for them.
- User-reported regression before 1.0.56: v1.0.55 emitted "Removed a wrongly linked Deezer release URL. The same URL is already correctly linked to: ..." followed by three source URLs; this wrongly presented duplicate linkage as the justification. Fix specifically in `makeEditNote` within the checker module.

## UI, QA, and next steps
- Follow the entire UXDT guidelines tree relevant to clear content, accessible actions, errors, and feedback. Preserve existing group-page button, results panel, editable review flow and MusicBrainz-native status styling.
- Validate that both `.user.js` and `.meta.js` have identical version/identity/update URLs, that the README immutable installer points to that version, and that other ToolBox modules remain unchanged.
- Source-level regression tests: mismatched Deezer duplicate removal; matching provider replacement; move-out/move-in; no GTIN evidence fallback; barcode correction; no duplicate attribution/add lines; non-destructive behavior for ambiguous links.
- Browser validation is still needed on real MusicBrainz release-group and release-editor pages, including multi-release and barcode mismatch cases. User should run Tampermonkey **Check for userscript updates**, test notes, and report results. Keep `Under construction ⚠️` until confirmed.

## 2026-10-08 - v1.0.57 Recording data visibility fix
- User requests that the "Recording data" panel, including "Copy recording titles to tracks" and "Copy recording artist credits to tracks", **never appears** on `https://musicbrainz.org/release/*/edit-relationships` or the beta equivalent. This is a page-visibility issue, not a request to remove either function from release creation/editing.
- Root cause in v1.0.56: the Recording Data to Tracks module used the wide `/release/*/edit*` URL gate, which also matches `/edit-relationships`. The block inserted into an unrelated `#tracklist` element.
- v1.0.57 adds explicit exclusion URL patterns for standard and beta `/release/*/edit-relationships*` to **only the Recording Data to Tracks module gate**. Existing regular release `/edit` and `/add` page behavior remains unchanged. Avoid touching the adjacent Duplicate Edit Checker and all other ToolBox modules.
- The source version and `.meta.js` manifest are both 1.0.57. Native `@updateURL` and `@downloadURL` are unchanged. README needs an immutable pinned raw link containing this update.
- Automated validation: 10 mocked URL-routing cases passed (normal/beta relationship page, relationship query, normal/beta regular release edit, edit query, normal/beta add, unrelated release/release-group). JavaScript syntax passed; adjacent modules and userscript identity/update URLs remained unchanged. Browser runtime/UI still needs user verification.
- Next: Tampermonkey > Check for userscript updates. Refresh the relationship edit page and confirm no "Recording data" panel or copy buttons. Confirm both buttons still show on a normal `/release/<MBID>/edit` page. Retain "Under construction ⚠️" until tested.

## 2026-10-08 - v1.0.58 integrated Credit Hoarder
- **Goal:** Merge *Credit Hoarder* into the *existing one-file MusicBrainz ToolBox* without deleting existing tools, requiring installation of a second script, or adding Beatport/BPTopTracker functionality.
- **Upstream project:** `majkinetor/musicbrainz-userscripts/userscripts/credit_hoarder`; upstream bundled JS blob `3609da1f25cc3ce5c6d4c054c087eafda4dc2134` (distributed source header version `2026.10.7.145215`). It declares `@license MIT`; retain attribution to majkinetor and contributors and link to upstream. The upstream root repository also contains a GPL-3.0 LICENSE; evaluate component licenses again before future redistribution beyond this integration if ambiguity arises.
- **Architecture:** Toolbox's own outer IIFE now runs the complete compiled Credit Hoarder body as a nested IIFE in the **same .user.js**; `MusicBrainz_ToolBox.meta.js` contains only the matching Tampermonkey metadata. The hosted Credit Hoarder module supplies its original import bar, name/alias/source-URL/release-context/co-credit identity review table, manual matching, source links, consolidated multi-provider import, role mappings, deduplication, Instant Fill, diagnostics, title-based remixer extraction, music-publisher/label and place relationships, and its native MB-editor dispatch. Its internal functions and UI remain upstream-style; this is a single-install integration, not a ground-up UI rewrite. Do not install the upstream standalone simultaneously; both attempt to claim `credit_hoarder` and only one may run, depending on version and userscript-manager injection order.
- **Providers:** Apple Music, Discogs, Deezer, Tidal, Qobuz, YouTube Music, Metal Archives, plus title-derived remixers. Upstream feature mode includes context/alias/URL/co-credit matching; users confirm an artist match before it is staged. Qobuz authenticated features still require that provider's existing account setup. MusicBrainz URLs already covered by Toolbox's standard/beta `@match`; extend `@match` for `tidal.com/album/*`, `listen.tidal.com/album/*` and `www.metal-archives.com/albums/*`. Add the upstream GM grants (`GM_info`, `GM_openInTab`, `GM_deleteValue`, `GM_addValueChangeListener`, `GM_removeValueChangeListener`) and provider `@connect` entries. Background provider-page runners work through GM storage and the same userscript identity.
- **Work creation guard:** Credit Hoarder upstream only tests whether the **recording** has a linked Work before staging a new one. To preserve the user's no-duplicate policy, Toolbox adds `toolboxVerifyMissingWork` to the bundled `dispatchWorks` creation branch; it checks the full global MusicBrainz Work title query for both original and featuring-stripped forms before allowing creation, refuses to create when exact-title Works exist, when search is incomplete, or when the MusicBrainz API errors. Use Toolbox's native indefinite 503 retry logic and at least 1700ms between Work-guard requests. This intentionally restricts upstream's `Use works -> create needed` behavior when evidence is ambiguous; do not remove or bypass this check. It does not override the independent, more precise Work resolution in `Apple Music works credits -> MusicBrainz` (a separate product outside Toolbox).
- **Review and dispatch:** Source review remains a separate Credit Hoarder import bar on the MusicBrainz relationship editor, but is packaged in the ToolBox userscript. Existing toolbox features (barcodes, recording matching, relationship helpers, artist-credit controls on regular release edit, etc.) stay present. Credit Hoarder stages release/recording/work relationships for user review; it does not automatically submit the current release editor. Explicit right-click/background artist creation is an upstream feature and can submit the separate newly created artist entity after direct user invocation. Do not confuse this with the final release-editor submit.
- **Important performance/UX:** The combined script is approximately 905 KB, may increase startup/parse cost, and has multiple provider-specific modules. Restrict Credit Hoarder execution to MusicBrainz, Tidal album and Metal Archives album hosts while existing Toolbox modules keep their previous route gates. Existing CH UX comes from its upstream review table; rework theme/consistency carefully after browser observation. Full UXDT web checks (keyboard/focus/reflow/contrast) cannot be declared passed without live browser testing.
- **Source checks:** Single userscript metadata block; compiled JavaScript parsed successfully; full upstream import bar and Toolbox modules coexist; source and `.meta.js` metadata match; all cross-origin match/connect/grant fields present; safe-Work path reached; 24 static/mock checks passed covering existing work, empty work, failed network, incomplete results, featuring variant, identity and distribution. These checks do *not* demonstrate live importing or browser accessibility/performance. Preserve `Under construction ⚠️` until a real browser test.
- **Distribution:** Version `1.0.58 - Under construction ⚠️`, native Tampermonkey update URLs remain pointing at `main`, README must have an immutable commit-pinned installer. No custom update checker, no separate user-facing script or repo and no Beatport code.
- **Next:** Update **MusicBrainz ToolBox** via Tampermonkey, disable any standalone Credit Hoarder userscript, then open an existing MusicBrainz release `/edit-relationships` page with linked source provider(s). Confirm the Credit Hoarder import bar appears, import one source and inspect the entity-review table and relationships, then test consolidated import with multiple linked services. The user can export Browser Debug Bridge JSON to reproduce failures. Check that the two `Recording data` copy buttons are absent on `/edit-relationships` but still present on ordinary `/release/<MBID>/edit` pages. Do not submit pending release edits merely to test this integration.

## 2026-10-08 - v1.0.59 - One unified Apple Music importer

- User reported **two Apple import buttons** after v1.0.58: Credit Hoarder's Apple source icon inside Toolbox **and** the separate `Apple Music works credits -> MusicBrainz` v2.3.22 panel. User explicitly rejected treating side-by-side features as a merger and required **one Apple entry point, no functionality loss, no duplicate UI, no duplicate Works or edits**.
- **Owner and frontend:** v1.0.59 uses the **Credit Hoarder Apple icon** as the single Apple import action within Toolbox. Its existing artist/entity review table, matching by URL/alias/context/co-credit, deduplication, consolidated multi-source import, role mappings and Instant Fill remain the shared workflow. The Toolbox's outer IIFE sets `document.documentElement[data-karpuzikov-apple-import-owner="toolbox"]` on release relationship editors, suppressing an inactive older `#am2mb-panel` from a simultaneously installed standalone script. An active import with results should not be removed. The standalone updater v2.3.23 detects the marker, defers UI injection and remains a full fallback when Toolbox is absent. **Users should update both installed scripts and refresh a clean tab** to avoid old-version duplicate buttons.
- **Album workflow parity:** The Apple icon can import credits from a linked Apple/iTunes album only after verifying its UPC against the current MusicBrainz release barcode when present. A dead or mismatched Apple link falls back to Apple catalog `filter[upc]` with strict normalized UPC equality across US, GB, DE, FR, UA, JP storefronts. If neither barcode nor verified Apple link exists, the user gets a clear error, not a guessed album. Album credits remain in Credit Hoarder's single provider pipeline and merged `All` workflow.
- **Direct song workflow parity:** The same import bar provides a collapsed, labeled **Apple Music: single song** option with a URL input (no second button). This reads Apple catalog song metadata and credits by ID, validates the Apple domain, normalizes featuring/punctuation while preserving Remix/Original/Live/etc., and requires one unique MusicBrainz release-track title match (or one unique disc+track slot in a repeated-title case). It maps the result to the exact medium/track position and runs the **same Credit Hoarder review/Instant Fill pipeline** as album imports. In `All` mode the single-song input does not reduce other providers' full-album scope.
- **Work safety parity:** v1.0.58's safety shim was insufficient; it merely refused to create any Work if the title already existed elsewhere. v1.0.59 adds a complete paginated Work title search, author name index narrowing for >8 same-title Works, and verification of `writer`, `composer`, `lyricist` or `librettist` relationships on the candidate. Only one verified existing Work may be reused; when there are no exact same-title Works, stage a new Work of type Song (17), lyrics language unspecified, on the MB recording's canonical title. Inconclusive, failed, partial or ambiguous lookups are manual, **never guess or stage a duplicate**. A persistent-on-page Set prevents a second staged Work of the same normalized title across provider imports. Original Work-import user settings remain visible: **Use works -> create needed** must be selected to stage missing Works; `create none` continues to skip creation.
- **No Beatport addition** or unrelated module changes. All original Toolbox tools remain, including the rule to suppress the Recording data copy buttons on `/edit-relationships`.
- **Tested statically/mocked**, not live in Chrome: 11 Work-lookup tests (zero/one/many candidates, author verification, wrong relation type, incomplete queries, server failures, cross-run staged-title guard); 15 Apple/packaging checks (single song ID, credits, title normalization including Safari Riot remix, strict URL, UPC confirmation and mismatched-link fallback, no guessed album, single icon, keyboard-usable expandable input, other Toolbox modules and syntax); native and standalone script syntax checks. Combined Toolbox ~916 KB; performance/accessibility/zoom/keyboard testing in real Chrome has NOT been performed. Preserve **Under construction ⚠️**.
- **Known limitations/risk to verify:** Original v2.3.22 and Credit Hoarder may represent some Apple metadata and roles differently; every role should be compared on a real release before claiming absolute parity. Distinct releases with no linked Apple album require valid barcode or a direct song URL. Source-page UI reflow and multiple provider import interactions still require browser testing. A standalone importer updated to v2.3.23 can run alone, but deliberately yields to Toolbox when both are loaded; an old standalone still needs to update. Never assume eight staged FAST X Works were already submitted. Do not reload that previously unsaved editor without preserving the user's edits.
- **Next:** Tampermonkey **Check for userscript updates** for BOTH ToolBox v1.0.59 and standalone Apple Music importer v2.3.23. On a fresh `/release/.../edit-relationships` tab, confirm one Apple icon, one collapsible song input and no standalone `am2mb-panel`. Test normal album import, exact UPC fallback, one Apple song URL, ambiguous Work title reuse and `Use works -> create needed`. Test `All` with multiple providers. Export Browser Debug Bridge JSON/screenshots. Review pending edits; never auto-submit. Check keyboard/focus and 200% zoom. Only after parity verified consider retiring the standalone installer.

## 2026-10-15 - v1.0.60 - Label-code header search

- Added a third, MusicBrainz-native styled **Label code** search form beside Barcode and Catalog number; same 180 x 25 px form, same header button/icon, numeric keyboard hint, Enter/click submit, accessible name. The group/header permit wrapping rather than clipping at narrow widths. Three independent forms, no additional confirmation or settings.
- Accepted label-code inputs include `LC-0193`, `LC0193`, `LC 0193`, `0193`, `00193`, `193` (case-insensitive LC). Strip prefix/leading zeros for equivalence; query numeric `code:` values with padding up through 5 digits (e.g. `code:193 OR code:0193 OR code:00193`). Do not treat label codes as release catalog numbers.
- Search MusicBrainz `type=label`, `method=advanced`. Query `/ws/2/label/` using the existing global 503 retry helper; navigate directly to `/label/<MBID>` only if the entire result set contains exactly one label with matching normalized `label-code`; otherwise open the regular label search results. On invalid input, use native HTML form validation and keep focus on the field. No data is edited.
- Existing Barcode and Catalog Number release searches remain unchanged; only the generic URL builder gained optional `type` defaulting to `release`.
- Validation: entire userscript parsed via JS Function compilation, seven valid-code equivalence cases and four invalid formats checked, and static routing/preservation checks passed. **NOT RUN:** real Chrome/Tampermonkey rendering/hover/focus/keyboard testing, responsiveness at narrow widths/zoom, live MusicBrainz Web Service availability and real label-search behavior. Remains **1.0.60 - Under construction ⚠️**.
- Next: Update via Tampermonkey > Check for userscript updates; test all four supplied inputs and a code shared by multiple labels. Verify one unique label opens directly, duplicates open results, and both original fields behave unchanged; inspect at 200% zoom. Preserve version/status until actual browser tests pass.

## 2026-10-15 - v1.0.61 Apple Music artist grid icon fix
- Report: screenshot of `https://music.apple.com/us/artist/gims/458659054` shows MusicBrainz logo only on BONNIE; other release cards lack MusicBrainz or Harmony indicators.
- Root cause in source: `scan(false)` every 5s and `MutationObserver` retrigger `decorateTarget` even while its request is queued. Every scan increments the DOM target generation, invalidating pending results. Queries are serialized with 1100ms spacing, making this highly likely on a large artist grid.
- Fix: a per-target-and-album in-flight promise (WeakMap) prevents redundant repeated scanning and keeps outstanding requests valid; a reused DOM node with a changed album still invalidates its old request; completion cleans up pending state safely.
- Card discovery also includes `[data-testid="product-lockup"]` and `[data-testid="lockup-control"]` containers with separate artwork album link and visible title; existing direct title, featured-release and product-lockup-link anchors stay supported. Deduplication uses visible title element identity.
- UI/control contract: existing 18px icon; hover and keyboard focus expose a destination label. Click/Enter opens a MusicBrainz release or Harmony lookup in new tab, with broken-chain badge for barcode-matched but unlinked release. No data changes and no extra user-facing controls. Cache, global unlimited HTTP 503 retry and MB throttling unchanged.
- Automated: full userscript syntax PASS; simulated repeated scans, single request/render, completion cleanup, recycled title DOM target and stale-lookup suppression PASS. **NOT RUN**: actual Chrome/Tampermonkey Apple Music page, screenshot validation, scroll/lazy-load, zoom and keyboard/pointer tests, live MusicBrainz responses and errors. Remains **1.0.61 - Under construction ⚠️**.
- Next: Tampermonkey > Check for userscript updates. Reload GIMS artist page and verify logo placement on multiple tiles, Harmony fallback for unmatched albums, no duplicate icons and continued progress under rate-limited requests. Confirm ordinary Apple album title icon unchanged.

## 2026-11-02 - v1.0.65 - Release-page track attributions behind "..."
- Request: reuse the existing label-disambiguation "..." collapse on `/release/<MBID>` pages, where relationship rows ("purchase for download:", "stream for free:", "streaming page:" and credits) carry hundreds of "(track N)" comments.
- Change (relationship-shortcuts module only): the toggle code from `collapseLabelDisambiguations` moved into `hideCommentBehindEllipsisToggle(comment, commentDescription)`; the label path calls it unchanged in behavior. New `collapseTrackAttributions` hides every `table.details td > span.comment` that has no `<bdi>` (artist disambiguations wrap text in `<bdi>` and stay visible; language-independent). `init` runs it on release pages before the early return that previously skipped them. Click toggles; hover title and aria-label carry the full text.
- Automated: Chromium on a saved release page (2362 comments): 2348 collapsed, 14 artist disambiguations visible, second run adds nothing, toggle open/close PASS, 15 ms; synthetic label table (element and plain-text comment) PASS; syntax PASS. **NOT RUN**: real Tampermonkey on live musicbrainz.org, beta site, keyboard/zoom checks. Remains **1.0.65 - Under construction ⚠️**.
- Known limit: also hides "(track N)" in credit rows, not only URL rows; per-item buttons (no delegation) are fine at ~2.3k.
- Next: Tampermonkey > Check for userscript updates, reload a large release page (e.g. `/release/1b807741-7dca-4282-8b17-e64baabfe4ee`), confirm "..." appears after each link and expands to the track text.

## 2026-11-12 - v1.0.66 - Collapse per-track link rows, [show]/[hide] toggles
- User correction to v1.0.65: hide only the per-track song links ("purchase for download:", "stream for free:", "streaming page:"), not "(track N)" comments; v1.0.65 also collapsed comments in release / release-group rows (e.g. Discogs). "..." had low visibility.
- Change (relationship-shortcuts module only): `collapseTrackAttributions` replaced by `collapseTrackLinkRows`. It collapses whole `td` cells inside `#bottom-credits .bottom-credits table.details` that contain `/url/` info links (language-independent), and adds a `[show]`/`[hide]` button to the row's `th`. `#release-relationships` and `#release-group-relationships` are outside `.bottom-credits`, so they are never touched. Credit rows (writer, publisher...) keep their "(track N)" comments.
- Shared helper renamed `hideBehindShowHideToggle(hiddenElement, hiddenDescription, insertToggle)`; label disambiguations use it too, so they also show `[show]`/`[hide]` (link colour, `LinkText`). Classes renamed to `mbtb-collapsed-content` / `mbtb-show-hide-toggle`.
- Automated: live musicbrainz.org release 1b807741-… with credits at bottom (code injected in the built-in browser): 3 rows collapsed (purchase for download / stream for free / streaming page), 0 hidden in Release and Release group sections, Discogs visible, 90 credit comments visible, [show]->[hide]->[show] toggles the cell, second run adds nothing. Syntax PASS. **NOT RUN**: real Tampermonkey install, inline-credits layout (not targeted), beta site.
- Known limit: only runs on page load; switching "Display credits at bottom" after load needs a reload.

## 2026-11-12 - v1.0.67 - Real fix: Release / Release group links visible
- User report on v1.0.66 (Yello "Baby", 551b4851-d59f-3e8f-a394-99e80c325846, credits at bottom): Release "Discogs:" and Release group "Discogs / lyrics page / other databases / Allmusic" still showed "...". v1.0.66 changed the wrong module.
- Root cause: the separate module **"Compact release-level external relationship lists"** (end of file, `enhanceReleaseRelationshipLinks`, MutationObserver) collapses every `table tr` whose header matches `linkCategoryPattern`, including `#release-relationships` and `#release-group-relationships`.
- Fix in that module only: skip rows inside `#release-relationships, #release-group-relationships`; toggle text `[show]`/`[hide]` (was `...`/`less`), colour `LinkText`, underline on hover. Deleted the duplicate `collapseTrackLinkRows` added in v1.0.66 (this module already covers per-track rows and re-runs on layout switches). Label disambiguations keep `[show]`/`[hide]` via `hideBehindShowHideToggle`.
- Automated: module code injected on the live Yello "Baby" page (credits at bottom): stream for free / streaming page => [show]; Release Discogs, Release group Discogs, lyrics page, other databases, Allmusic, Wikidata visible; credit rows visible. Syntax PASS. **NOT RUN**: real Tampermonkey install.
- Lesson: before changing a UI behaviour, grep the whole file for every module producing it (here two "..." toggles existed).

## 2026-11-12 - v1.0.68 - Song-link collapse on every MusicBrainz page
- User confirmed v1.0.67 works on release pages, then asked that the "purchase for download:", "stream for free:", "streaming page:" rule applies everywhere, recording pages included.
- Change ("Compact external relationship lists" module only): gate changed from `/release/` paths to any `musicbrainz.org` host (incl. beta). Non-release pages collapse only rows whose header is exactly one of those three phrases (`songLinkPattern`); release pages keep the wider `linkCategoryPattern` for per-track rows. `#release-relationships` / `#release-group-relationships` stay excluded.
- Automated: module injected on live recording c23582c5-8528-4821-9de7-e13e30799d1d (GIMS "Thomas Shelby"): purchase for download / stream for free / streaming page => [show]; recording of visible. Syntax PASS. **NOT RUN**: real Tampermonkey install; artist / release-group / work pages.
- Known limit: matches English relationship phrases; other MusicBrainz UI languages are not collapsed.

## 2026-11-12 - v1.0.69 - Collapse only lists with more than 3 links
- User request: hide links only when a row has more than 3 links.
- Change ("Compact external relationship lists" module only): a row is collapsed only when its cell has more than 3 `a[href^="/url/"]` ("[info]") links, i.e. more than 3 URL relationships; 1-3 links stay visible. Replaces the old "has any link" check.
- Automated: live counts via the [info] selector — recording c23582c5-…: purchase for download 10, stream for free 16, streaming page 20 (collapsed); Yello "Baby" release rows 0-3 (visible). Syntax PASS. **NOT RUN**: real Tampermonkey install.

## 2026-11-24 - v1.0.70 Header search layout fix
- User report: in a narrow window the Barcode / Catalog number / Label code header fields wrapped and pushed the native search over the menu bar.
- Fix: header search container no longer wraps; the three quick-search forms shrink (flex, min 80px each) instead of using fixed 180px absolute-positioned inputs.
- Browser visual test on real MusicBrainz at narrow/wide widths: NOT RUN.

## 2026-11-29 - v1.0.71 setlist.fm live disambiguation
- New module (end of file): on `www.setlist.fm/setlist/*` shows a button under the headline with `live, YYYY-MM-DD: Venue, City, Country` (MB Style/Recording#Live_recordings); click copies it. Date from `meta[name=description]`, venue from the `/venue/` link; England/Scotland/Wales/Northern Ireland -> UK. Fails fast (throws) if date/venue missing.
- Automated: syntax PASS; Skepta Alexandra Palace -> `live, 2016-12-02: Alexandra Palace, London, UK`. **NOT RUN**: real Tampermonkey on live setlist.fm.

## 2026-11-29 - v1.0.72 Busy MusicBrainz retry
- User report: ISRC match gave zero matches for 37 ISRCs while MusicBrainz returned "busy" (503). User rule: when busy, retry at once until the request goes through.
- Global 503 layer delay is now max(Retry-After, 1 s) (was 5 s floor). Recording matcher `searchByIsrc` and `verifyRecordingHasIsrc` now retry 12 s timeouts forever instead of marking the track Review.
- Root cause of the user's zero matches NOT confirmed (no results text/release link yet). **NOT RUN**: live Tampermonkey test.

## 1.0.73 - Repeat edit (MBS-14363)
- Button on failed/cancelled single `Edit recording` pages. Opens a seeded recording edit (artist credit, name, length, disambiguation); never submits. Other edit types are not supported yet.
- The .meta.js manifest was empty since 1.0.72 (blocked updates); regenerated from the userscript header.
- Signed-in browser test: NOT RUN.

## 1.0.76 - Already-applied edits
- Clicking Repeat edit compares with the current recording. If nothing would change, it says so, and the button is not shown for that edit again (GM key repeat-edit-applied:<id>).
- Open: user saw an unchanged form on edit 158694843 although its credit order differs from the current one; seeded form not verified signed in.

## 1.0.77 - Repeat edit for Edit medium
- Restores track titles, numbers, lengths and artist credits in the release editor where they still match the edit's old values. Skips added/removed/moved tracks, recording changes and removed or merged artists. Never submits. Other edit types show 'not supported yet'.
- Signed-in test on edit 147045594 (script injected, not Tampermonkey): 32 changes restored, tracks 8 and 18 skipped. Nothing submitted.
- Next: artist, label, release and other entity edits, then relationships and links.

## 1.0.79

- Repeat edit (medium): recordings stay linked when titles, lengths or artists are restored (the editor unlinks them unless `name.saved`/`length.saved` are moved along).
- Merged artists are followed through their "Merge artists" edit (`/search/edits` + `/edit/<id>/data`).

## 1.0.80

- Dedicated page: `README.md` in this folder. Edit notes and `@homepageURL` point to it; keep its feature list current.

## 1.0.81

- Moved to its own repo, `karpuzikov/musicbrainz-toolbox`. Develop here. On each release also copy the `.user.js` and `.meta.js` to `karpuzikov/userscripts/musicbrainz-tools/toolbox/` while old installs still update from there.
- The recording matcher ISRC cache stays in `karpuzikov/userscripts`.

## 1.0.82

- "Repeatable edits" finder: marked edit search (`&repeatable=1`) filtered client-side from `/edit/<id>/data`; about 1 request/s, misses cached in `repeat-finder-done`. Recording artist changes whose artists are already present (any order or join phrase) are not offered.

## 1.0.83

- Rule: every edit note says what the script did, not only the script link. Use `mbtbNote(current, what, SCRIPT_URL)`.

## 1.0.84

- Fixed: Repeat edit called `medium.loadTracks()` while the editor was already loading. A second load detaches the visible rows from the tracks (medium Guess case and "Copy all ..." change nothing on screen). Never load a medium that is loaded or loading.

## 1.0.85

- Copying track titles from recordings adds nothing to the edit note (user request): titles are often changed by hand afterwards.

## 1.0.86

- Repeat edit and the finder compare "video" changes.
- The finder never lists edits with a "no" vote, and no longer searches the "Failed vote" status.

## 1.0.87

- Finder rule (user requirement): an edit applied or replaced by ANY other edit is never listed. A field counts only while it still holds the pre-edit value (credits compared by text, so merges alone do not count).

## 1.0.88

- Repeat edit on a medium edit checks the medium first and says "Already applied or replaced" (or that only recording links remain, unsupported) without opening the editor.

- 1.0.89: "Scan wrong recordings" on artist recordings and release pages (title differs or length off by 8 s+), suggests a same-artist recording and prefills relinking in the release editor.

- 1.0.90: wrong recordings scanner also on recording pages.

- 1.0.91: recording pages highlight mismatching track titles/lengths without scanning.

- 1.0.92: recording pages have a sidebar "Fix wrong recordings" button instead of the scan button.

- 1.0.93: title (red) and length (orange) mismatches coloured differently; label disambiguations hidden on recording pages.

- 1.0.94: recording page queues fixes from highlighted rows (one search per title), manual-review rows can queue a new recording, "Open edits" submits; release pages highlight wrong links.

- 1.0.95: all wrong-recording buttons use the ListenBrainz button style; scan button moved to the sidebar.

- 1.0.96: generated edit notes are added once; deleting them no longer brings them back.

- 1.0.97: clearer search progress text.

- 1.0.98: one-letter spelling variants and "(original)" are no longer flagged as wrong links.

- 1.0.99: swapped letters ignored; parenthesis-only title differences are yellow.

- 1.0.100: rmx/remix, radio edit and "(Pilule bleue)" ignored; "Set recording" lets you pick the fix recording by link or MBID.

- 1.0.101: "(Pilule Violette)" ignored too.

- 1.0.102: titles on the Corazón (remix) recording are not flagged (TITLE_OK list).

- 1.0.103: "One recording for all" sidebar button applies one hand-picked recording to every highlighted track.

- 1.0.104: one hand-pick button per song (title and length range) instead of one for all.

- 1.0.105: artist scan lists songs with wrong links in the sidebar as it finds them.

- 1.0.106: "mix" and "remix" (and "rmx") are treated as the same word.

- 1.0.107: header search boxes stay on the account menu row and shrink instead of wrapping.

- 1.0.108: release pages with a Deezer link get a sidebar "Import Deezer ISRCs" button (replaces MagicISRC, which broke on a MusicBrainz CORS error at /oauth2/userinfo). First click previews, second click submits one recording edit per track using the editor's session and the recording edit form. Deezer data via GM_xmlhttpRequest to api.deezer.com. Verified: Deezer API returns isrc/disk_number/track_position; form body rebuild checked against a real edit page (not POSTed). NOT RUN: real submit and in-Tampermonkey UI check.

- 1.0.109: ISRC import is now a full MagicISRC replacement. Release pages get a sidebar "Submit ISRCs" button opening a one-line-per-track box (paste ISRCs; loose lists are read in order), live preview with "already there" and repeated-ISRC warnings, then one recording edit per track via the recording edit form with the user's own session. Seed links work: magicisrc.kepstin.ca URLs (isrcM-T, isrcN, mbid/musicbrainzid, edit-note) redirect to the MusicBrainz release page and open the panel prefilled, so Harmony/Apple Music/other tools keep working. Deezer-linked releases prefill from Deezer. NOT RUN: real submit and in-Tampermonkey UI check.

- 1.0.110: censored titles (F**k = Fuck) are not flagged as wrong links.
- 1.0.111: release editor adds a short Beatport release link (https://www.beatport.com/release/-/<id>) next to a full one, with an edit note.
- 1.0.112: Add release copies the artist credit of a chosen release group to the release (MusicBrainz only did this for an empty artist), with an edit note.
- 1.0.113: pasting a release link into the release editor's "Release group:" field selects that release's release group.
- 1.0.114: a release link pasted into any release group field (relationship dialogs, series, etc.) is swapped for its release group.
- 1.0.115: release group pages propose "single from" connections (singles/EPs <-> albums sharing a recording) with a prefilled edit link and edit note.
- 1.0.116: Add cover art gets Tidal covers through Harmony (seeded links, ECAU "Import from Tidal", pasted links) when tidal.com is blocked.
- 1.0.117: Tidal covers fetched through Harmony are marked Front, like ECAU does for seeded images.
- 1.0.118: Releases (and release groups) without a Front image get MusicBrainz's artwork icon with a plus, linking to Add cover art.
- 1.0.119: The add cover art "+" is a small badge inside the icon's frame (no longer over the title), green in dark mode too.
- 1.0.120: On release pages without a Front image, the "Cover art (N)" tab becomes "Add cover art" and opens the Add cover art page.
- 1.0.121: The add cover art icon takes the native icon's place (blank spacer or artwork icon), so titles no longer shift.
- 1.0.122: Proposed connections shows its progress in its row (loading, checking recordings N of M) and ends with the proposals, "done: nothing to propose" or "failed".
- 1.0.123: Proposed connections status shortened: "Proposed connections: loading…" then "none" / "failed" (or the proposals).
- 1.0.124: Proposed connections row is labelled with the relationship phrase ("associated singles/EPs:" or "single/EP which was taken from:") from the start.
- 1.0.125: Proposed connections go into the page's own "associated singles/EPs" / "single/EP which was taken from" row when it exists (no second label); there the loading note just disappears when nothing is found.
- 1.0.126: One retry layer for every MusicBrainz request (fetch and GM_xmlhttpRequest): retried every 1 s, no limit, until answered; proposed connections never shows "failed".
- 1.0.127: Page layout settings in the userscript menu (☑/☐, reload on click). Right-sidebar sections can each be hidden (default: all); Buttons, Editing and Subscriptions move inline under the title; an empty sidebar is hidden so the main table is full width. MusicBrainz pencil icon (.edit-item) after every entity link opens its edit page. Relationships column: duplicate links (same album id across slug/storefront/link type) shown once, at most 4 logos per line.
- 1.0.128: No edit pencil after artist links.
- 1.0.129: Relationships column audit fixes: one MusicBrainz icon per relationship type (title lists all targets), site icons from MusicBrainz own favicon classes by host (Genius, Musik-Sammler, Offizielle Charts...), MusicBrainz generic no-favicon instead of the arrow box, fixed 20px grid columns.
- 1.0.130/1.0.131: No edit pencil after label or area (country) links (1.0.130 missed the pattern change).
- 1.0.132: No edit pencils in Relationships sections (table.details, #...-relationships).
- 1.0.133: mb. MASS MERGE RECORDINGS (jesus2099, div#MMR2099userjs120382, inserted before h2.collections) was swept into the moved Editing section and took a full row: now hidden except on release pages, shown there as one inline link under the title and opened as a dropdown. Panels in the title line (ISRC, MMR) open as dropdowns; other scripts' boxes there stay inline-block.
- 1.0.134: Proposed connections: an EP is proposed only if it shares all but at most 2 of its tracks with the album (best-matching EP release; track counts from recording search, now used for all lookups). Singles unchanged.
- 1.0.135: RULE no added element takes a whole row (SOFTWARE_RULES.md). Check barcodes button inline in the list heading; ToolBox status lines inline. Wikipedia extract hidden (setting). Relationships-section external links shown as one row of site icons (MusicBrainz favicon classes). Editing/Subscriptions/buttons moved to the right end of the tabs line, styled as plain links; other scripts' boxes become a link that opens a dropdown; "Add" links grouped in an Add menu. Relationships column fixed width, 8 per line on artist pages. Release-page credits with more than 3 lines behind [show]. Release pages keep cover art, release information, additional details, labels and release events in the sidebar by default (own settings).
- 1.0.136: New UI (mbtbUi). Line 1 = site's own tabs; its Editing/Subscriptions/ListenBrainz links become real tabs (same markup/style) at the right, duplicates of existing tabs dropped, "Add …" links in an "Add ▾" menu tab. Line 2 = "ToolBox:" tab line (div.tabs.mbtb-tools) with every script function as a tab; panels open as dropdowns under their tab (sticky ones stay open while ticking the tracklist), statuses inline. Other scripts' sidebar boxes/buttons become ToolBox-line tabs; the original MMR box is hidden (replaced). Existing tools moved there: Scan/Fix wrong recordings, Submit ISRCs, Check barcodes (+ Check results), Repeat edit. Shared helpers: mbtbEl, mbtbCreateEdits (/ws/js/edit/create, one request for many edits), mbtbRowId (/ws/js/entity), mbtbWs, mbtbEachTrackRow. Ported as own implementations: sortable table columns (loujine), Mark as video (loujine), Recording comments (murdos), Merge recordings + RG "All recordings" (jesus2099 MMR), merge helper: row IDs/oldest target/facts/"Replace merge queue"/instant remove-cancel (jesus2099 MERGE HELPOR 2), disc ID track lengths: Disc IDs tab tooltip + "Set track lengths (n)" only on click, unique fitting disc ID only (Anakunda), cover art dimensions via 64 kB range reads (ROpdebee). Users should disable those 7 original scripts.
  Tested logged out in a browser (fake login marker): both lines, panels, MMR pairing (order/title), comments/video inline inputs, RG All recordings (61), barcode tabs, disc ID tooltip, CAA dims. NOT RUN: real edit submissions (video, comments, merges, track lengths, ISRCs), logged-in Editing tabs/Add menu, merge pages, Repeat edit, Content-Range file size under Tampermonkey.
- 1.0.137: Setting "hide-tabs" (on): Tags, Change data quality, View annotation history and Play on ListenBrainz tabs hidden. Shared tracklist ticks (mbtbTicks) for Mark as video and Recording comments: click, Shift+click range, drag over boxes; ticked rows highlighted; ticks kept between the two tools. Recording comments: "Apply to ticked" sets one comment on the ticked recordings, plus per-track boxes. Panels laid out with mbtbUi.formRow (controls side by side, action at the right). Tested logged out in a browser (fake login marker); NOT RUN: real edit submissions.
- 1.0.138: Setting "compact-header" (on): header logo cropped to the icon, site menus (About us … Documentation) moved onto the account menu line, language menu only on the main page, table.tbl cells vertical-align middle. Setting "compact-release" (on): release tracklist Rating column hidden; Credits section (medium credits + release/release-group relationships) collapsed behind one "show all (n)" button in the Credits heading, except associated singles/EPs, included in and manufacturing relationships; the old per-row [show]/[hide] toggles are off on release pages. Edit pencils no longer added in h1/p.subheader or for links to the page's own entity (Edit tab duplicates). Tested logged out in a browser; NOT RUN: logged-in header, main page language menu.
- 1.0.139: compact-header: header height auto (was fixed 62px for the second menu line) and #page top margin removed, except on the main page. Tested logged out.
- 1.0.140: Setting "isrc-acoustid" (on): release tracklist ISRCs and AcoustIDs columns (after murdos UI enhancements ISRC column). Data cached in GM "recording-cache" per recording for 7 days (max 30000); ISRCs from one ws/2 release request, AcoustIDs from api.acoustid.org list_by_mbid in batches of 50; ISRC submit drops the recording from the cache. mbtbWs now retries every 1 s on network error/timeout/429/5xx. Footer hidden except on the main page. Tested logged out; NOT RUN: Tampermonkey storage, cache hit on second visit.
- 1.0.141: compact-header: About us, Products and Documentation header menus hidden except on the main page (Search and Editing stay).
- 1.0.142: ISRCs/AcoustIDs columns shrink to their content (width 1%, nowrap); were 150/240 px with empty cells.
- 1.0.143: Setting "acoustid-check" (on): recording Fingerprints page compares the AcoustIDs. Per AcoustID track: acoustid.org/track page -> most-submitted fingerprint id, length, submissions; acoustid.org/fingerprint page data-fp (first 2 min) -> similarity = acoustid.org Compare score (1 - 2*BER at best offset within ±80 frames, ≥half overlap). Single-linkage groups at ≥50 %; group A = linked group with most log2(submissions), lengths within 15 s of the MB recording length weighted fully. Columns Group/Match(bar, median to group A)/Length/Submissions; rows red <25 %, amber 25-50 % or other file length, green tint for unlinked ones that match (relink?). Status inline in the h2. Cache GM "acoustid-fingerprints" 7 days, 300 tracks. Also fixed a stray backspace char in the Repeat edit "no votes" regex (was \x08, now \b). Tested logged out via local proxy on recording 37cbe987 (46 AcoustIDs, ~7 s).
- 1.0.144: Panels that work with the page (Recording comments, Mark as video, Merge recordings, Submit ISRCs) are now small draggable windows in the bottom-right corner with a title bar and close button, so they no longer cover the tracklist.
- 1.0.145: Recording disambiguation shown after the title in the release tracklist (MusicBrainz itself does not show it there); cached with the ISRCs.
- 1.0.146: Edit notes use one short style: the basis ("Same barcode…", "Matched by…"), then "Added:/Removed:/Changed: …", then the script link. Merge notes list what the merged entities share; no numbering, no "Why:", no "Checked for duplicate pending edits".
- 1.0.147: A BPTopTracker release, artist or label link pasted into the external links editor is replaced by the Beatport link, and its short /-/ form is added.
- 1.0.148: Pasted BPTopTracker track links are converted too; recording add and edit pages included.
- 1.0.149: The "Add ▾" menu items are no longer cut off, and the menu sits between Overview and the next tab.
- 1.0.150 - Under construction ⚠️: release pages keep the Relationships "external links:" icon row visible when Credits is collapsed (compact-release KEEP list). Do not fold it behind "show all" again.
- 1.0.151: A pasted Apple Music album link gets both "purchase for download" and "streaming page". Release group pages show the sidebar's cover art and information again, like release pages.
- 1.0.152: Beatport - MusicBrainz Importer 1.5.21 merged (own block at the end of the file; the rest of ToolBox does not run on Beatport/BPTopTracker; its edit notes link to ToolBox). Make further importer changes here, and disable the standalone script (duplicate buttons otherwise). Tested: MusicBrainz release page in a browser, node smoke run on all three sites. NOT RUN: Beatport and BPTopTracker pages in a real browser, any import.
- 1.0.153: Broken-link logo seeding also changes the MusicBrainz barcode to Beatport's fuller form when they differ only by leading zeros (0602557741261 -> 00602557741261). Checked in node with the real release's data; not run in the real editor.
- 1.0.154: Barcode edit-note line says "Added: the leading zero to the barcode"; "Changed:" is only for a different number.
- 1.0.155: Every Beatport link goes in as is and as /<kind>/-/<id>: importer (new releases, artist/label/recording links, broken-link logo) and any link in release, recording, artist and label editors. Checked in node; no real submission.
- 1.0.156: Import edit notes: one "Added: the release from <url>" line, plus "Matched by ISRC: N of M tracks to existing recordings" when recordings were matched.
- 1.0.157: Tracks the Beatport import could not match by ISRC are named (with the reason) next to the Add release heading, stay highlighted on the Recordings tab, and are listed in the edit note. Checked in node; not run with a real import.
- 1.0.158: A track whose ISRC is on several recordings is flagged too (warning, highlight, edit note). ISRC submission link's edit note follows the short style. Post-import ISRC proposal for recordings lacking it already existed (release actions). Checked in node only.

- 1.0.159: Apple Music MusicBrainz status is faster (Apple barcode fetched in parallel, URL search and barcode search queued together, strict 1 request/s queue with no first-request delay). Unlinked / not-found results are cached 30 min (was 15 s); tab focus re-checks them at most every 60 s. Found results stay cached 30 days.
- 1.0.160: Visible loading state (global rule, 2026-12-12): every album on Apple Music artist grids shows a spinner until its lookup finishes (tooltip: done count; "still waiting, retrying" if no answer), the heading shows "MusicBrainz 12/30..." then "30/30 ✓"; the album page shows a spinner beside the title while checking. NOT RUN: real Chrome/Tampermonkey screenshots during and after loading (required by the new rule); remains Under construction.
- 1.0.159: Sidebar sections are shown by default on every page except release pages (recording ISRCs, ratings, tags, external links... were hidden since 1.0.127; nobody asked for that). Release pages keep their own defaults. Per-section menu switches still override.
- 1.0.160: Sidebar Collections, Tags and Rating hidden by default on every page (menu switches still show them).
- 1.0.161: Release pages: a copy icon before the artist's name in the heading works as MusicBrainz's "Copy credits" (stores the release artist credit in localStorage copiedArtistCredit; "Paste credits" in any artist credit editor uses it). Tested logged out: icon placed, stored JSON written. NOT RUN: pasting in the real editor.
- 1.0.162: Release add/edit pages: "Parse lengths" tool. Paste durations (3:45, 3m 18s, 198, 3.45, 1:02:03, or a pasted tracklist line, last time wins), Apply sets the tracks' lengths in order via formattedLength. Tested against a stubbed editor in Node only. NOT RUN: real add/edit page (needs login).
- 1.0.163: "Parse lengths" is a button in the tracklist button row (after Swap track titles with artist credits), opening the small window; its tab is gone. NOT RUN on the real editor (needs login).
- 1.0.164: Renamed to "Time parser" and placed right after "Track parser".
- 1.0.165: Time parser no longer adds a tab to the ToolBox line (detached tool: window only, opened by the tracklist button).
- 1.0.166: Time parser shows its status inside its window (N read, M changed; 'tracks already had these lengths'). Before, the status was hidden, so applying lengths equal to the existing ones looked like nothing happened.
- 1.0.167: Time parser = jesus2099's track length parser (mb_SUPER-MIND-CONTROL-II-X-TURBO, GPL-3.0-or-later / CC-BY-NC-SA-4.0), button after Track parser in each medium; prompt for the text, Ctrl erases, Shift = all media. My own parser window removed. Tested on the real release add page (signed in, built-in browser): erase and apply both work, nothing submitted.
- 1.0.168: Copy credits icon also before every track's artist in the release tracklist (credits read from the page: credited names + join phrases). Tested in the built-in browser on a real release: 23 icons, stored credits correct incl. 3-artist credit.
- 1.0.169: Before each artist (heading and tracklist): copy icon + an edit pencil per artist, both in the exact style of ToolBox's own pencils (12px, 55% opacity, 'icon' classes). Tested in the built-in browser on a real release: 23 copy icons, 28 pencils, stored credit correct.
- 1.0.170: "Replace merge queue" is a native button in the same row as the site's merge buttons (was a ToolBox tab). Tested in the built-in browser on a real ISRC page: computed style identical to the native button.
- 1.0.171: (1) Add menu was a full-width broken row on pages without a ToolBox line (artist pages): the tab styles were only injected with the first tool; now injected whenever the Add menu or native tabs are built (addStyle idempotent). (2) No pencils on artists (never were meant to be). (3) Copy-credits icon redrawn in the pencil's own palette (yellow/grey/pink-free), same 12px/.55 opacity. Tested in the built-in browser on the real artist page and on The Other Side release.
- 1.0.172: Artists in the release heading and tracklist get the page's own pencil AFTER each name (like titles), the copy icon stays BEFORE the credit. Pencil identical to the title pencil (same image/size/opacity/margin). Tested in the built-in browser on The Other Side release.
- 1.0.173: Copy-credits icon is now MusicBrainz's own copy icon (static/images/icons/copy.png, famfamfam Silk, embedded) instead of my drawn one. Tested in the built-in browser: icon loads, copy still stores the credit.
- 1.0.174: RULE: only MusicBrainz's own icons (musicbrainz-server/root/static/images/icons, embedded as MBTB_ICONS). Swapped: window close mark -> delete.png, importer search magnifier -> search.svg, Apple/Beatport lookup spinners -> loading.gif, generic relationship link glyph -> external.png. Tested: close mark on a real release page. NOT RUN: Discogs search button, Apple Music spinner, relationship glyph (need those pages). Left: MB logo and the broken-chain emoji badge (the user's requested 'broken link' logo).
- 1.0.176: Release heading and tracklist: ONE copy icon and ONE pencil (edit the credit's first artist), both BEFORE the artist credit, not per artist. Pencil identical to the title pencil. Tested in the built-in browser on The Other Side release.
- 1.0.177: EVERY ToolBox pencil is now BEFORE its name (titles, works, releases, release groups... everywhere the pencils module runs), not after. Tested in the built-in browser: release page 40/40 before, artist discography 24/24 before.
- 1.0.178: removed the pencils from the artist column and the heading (never requested; they came in 1.0.172/176). Artist credits keep only the copy icon, before the credit. Tested in the built-in browser: 0 artist-column pencils, 15 copy icons, 40/40 title pencils before.
- 1.0.179: Copy credits icon also in the Artist column of artist pages (/artist/<mbid>[/releases etc.]) lists, before each credit. Tested on Eva Cassidy: 24 icons, 3-artist credit copied correctly, size/opacity equal to the pencils.
- 1.0.180 - Under construction ⚠️ (2026-12-12): eight UI audit bugs fixed. (1) Relationships column: heading is now "Links", as wide as its logos (max 8 artist pages, 4 elsewhere), titles break between words with an 8em minimum. (2) Added header search boxes: buttons no longer absolutely positioned. (3) Credit Hoarder bar is an "Import credits" dropdown on the ToolBox line with page-style controls (never pinned, never in the page heading). (4) No added rows: recording-data and remixer buttons sit in the medium's button row; recording matcher opens from a button by "Options"; Fill Dates and Remove all external links sit in their fieldset headings. (5) Unsorted columns show no arrow. (6) Sidebar links are one "More" menu; "Add" folds into it when the tab row would wrap. (7) Event art stays in the sidebar. (8) Floating panels stay on screen at 375 px. Also: the toolbar style no longer collapses the native tab row on pages without a ToolBox line. Do not bring back full-row fieldsets or a fixed column width. Checked in the built-in browser with stand-in GM functions (375-1280 px, signed in, saves blocked, nothing submitted); a Discogs import was run to the review step. Residual: release group page scrolls about 36 px more than without the script at 1024; header search fields get narrow at 800; the review table scrolls inside the dropdown at 800. NOT RUN: real Tampermonkey in Chrome, finishing a credit import, running the recording matcher, remixer button on a release with remixers, multi-medium release. UI_UX_RULES.md is still not mirrored in this repository. Fixed before publishing: buttons inside a fieldset heading change its textContent, so heading matches must use the legend's first text node (Fill Dates and Replace with [Worldwide] had stopped working). Clicked and working: Fill Dates, Worldwide, Remove all external links, both copy-recording buttons, matcher run (0 to match) and its ISRC dialog. Also fixed: logo cells keep a minimum width (40px for 2+, 60px for 7+ logos) so crowded release tables do not stack them one per line; Recording matcher button moved from the bottom Options box to the Tracklist heading line (was below the fold). Heading buttons now use styled-button (Remove all external links had lost its red style).
- 1.0.181 - Under construction ⚠️ (2026-12-12): the user's review of 1.0.180. USER RULES (keep): no floating panels, mini windows or dropdown menus; buttons are an icon plus one or two words, never a sentence; titles and their artists never wrap when it can be avoided; no Rating column anywhere; no relationship logos on artist pages. Done: Links column gone on /artist/* (kept on release group, label, recording pages); Rating column hidden in every list; names stay on one line (other columns wrap first, then only names over 30 characters, only if the page would scroll sideways); sidebar links are icon buttons beside the page heading (words drop when they do not fit, Add words last); copy from recordings is a 'Copy' button in the Title and Artist headings, per disc; recording matcher is buttons in the 'recording' heading, results marked beside each Edit button, ISRCs typed in an inline column, Unlink asks by a second click, GitHub token typed inline; Submit ISRCs, Mark as video, Recording comments and Merge recordings sit in the tracklist's Title heading; All recordings swaps the release list in place; Worldwide button shortened. Also fixed: track-row lookup picked the pencil link (comment boxes sat before titles); label notes on pending-edit links stayed expanded; closed tools no longer add boxes after a slow load. Tested in the built-in browser with stand-in GM functions (800-1280 px, signed in, saves blocked, nothing submitted). NOT RUN: real Tampermonkey in Chrome, any actual submit (ISRCs, video, comments, merge), matcher on unlinked recordings, ISRC match run, multi-disc release, release add page. Left as windows: duplicate edit check and barcode result overlays, Credit Hoarder's inner pop-ups, browser confirm/prompt dialogs elsewhere.
- 1.0.182 - Under construction ⚠️ (2026-12-12): the user's review of 1.0.181. USER RULES (keep): tracklist tools are one button each beside the "Tracklist" heading; the click opens ONE small field and a tick beside every track; the value goes to all tracks, or to the ticked ones; no per-track text boxes, no floating windows. Buttons are small, always have words (never icons only) and use the site's own words ("Add annotation", not "Note"); they sit beside the page name, never floated far right. Show an action only when it has something to do. Done: Edit disambiguation (replaces Recording comments), Submit ISRCs, Mark as video, Merge recordings and Scan wrong recordings beside "Tracklist"; merges need a second click, skip pairs over 15 s apart unless ticked, keep the older recording; "Add ..." links follow the page name, other links follow the type line; artist pages show MusicBrainz relationships as short badges after each title (singles, included in, remixes, live, covers, mash-ups); label notes open from an information icon instead of "[show]"; "All recordings" is now "List recordings" / "List releases"; Fill dates only when an event date differs, beside "Add release event"; small Fill dates, Worldwide and Remove all buttons; matcher buttons on the Tracklist heading line and tight length columns. Tested in the built-in browser with stand-in GM functions (800, 1100, 1280 px, signed in, saves blocked, nothing submitted). NOT RUN: real Tampermonkey in Chrome, any actual submit (disambiguation, ISRCs, video, merge), multi-disc release, release add page, Deezer ISRC prefill, MagicISRC link, matcher on unlinked recordings.

## 2026-12-12 - v1.0.183 review fixes - Under construction ⚠️
- Artist pages: relationship icons moved out of Title into their own "Relationships" column (added only when a row has one).
- Release editor: "Fill dates" sits above the first date, "Worldwide" above the first country (user-requested line). MusicBrainz's Edit buttons and text buttons in table rows are 20 px; Cancel/Next/Finish unchanged.
- Narrow windows: titles in tables with the relationship column may wrap as a last resort instead of the page scrolling sideways.
- Rejected by the user, not yet redesigned: Edit disambiguation, Submit ISRCs, Mark as video, Merge recordings, header page buttons.
- Checked in the built-in browser at 800 and ~1000 px with saving blocked. NOT RUN: real Tampermonkey, any submit, other artist tabs.

## 2026-12-12 - v1.0.184 actions live where MusicBrainz keeps its own - Under construction ⚠️
- User rule: added functions blend into existing UI; no separate "ToolBox:" bar or header buttons where the page already has a place.
- Link actions (Repeat edit, Check barcodes, List recordings, fix wrong recordings, disc ID lengths) are sidebar links under "Editing" (under "Raw edit data" on edit pages).
- The site's own sidebar links and other scripts' boxes are no longer moved into the header.
- Still on their own controls: tracklist tools (rejected, to be redesigned) and panel tools (Import credits).
- Checked: edit 159505470, a release page, a release group, saving blocked. NOT RUN: real Tampermonkey, clicking the moved links through, disc ID and fix-recording pages, pages without a sidebar.

## 2026-12-12 - v1.0.185 tracklist tools - Under construction ⚠️
- User-chosen design: the five tracklist tools are sidebar links under "Editing"; "Edit disambiguation" copies murdos's set-recording-comments layout (X11, Michael Wiencek): a field beside every title, "Set all visible comments to", edit note, votable, submit. ISRC, video and merge use the same form style under "Tracklist".
- Checked on one release with saving blocked. NOT RUN: real submit, real Tampermonkey, multi-disc, scan wrong recordings.

## 2026-12-12 - v1.0.186 mixed Latin/Cyrillic letters - Under construction ⚠️
- Ported "MusicBrainz Ukrainian mixed-script detector" (MIT, greasyfork 578119): mixed words highlighted in tracklists and lists.
- Added one-click fix: sidebar "Fix mixed letters (N)" on release and artist recordings pages submits corrected recording titles after showing old → new; release editor "Fix mixed letters" button rewrites release and track titles (user reviews and submits). Artist names and credits are not changed. Words with a letter that has no look-alike are left highlighted.
- Checked with faked titles and saving blocked. NOT RUN: real submit, a real mixed-script release, artist recordings page, release add page, real Tampermonkey.

## 2026-12-12 - v1.0.187 own sidebar section - Under construction ⚠️
- User choice: the script's sidebar links sit under their own "ToolBox" heading, after MusicBrainz's "Editing" links (end of the sidebar on edit pages), never inside the site's list. The "other sections" layout settings do not hide it.
- Checked with saving blocked: artist recordings, release, release group, edit page. NOT RUN: real Tampermonkey, real submit.

## 2026-12-12 - v1.0.188 disambiguation fields no longer widen the page - Under construction ⚠️
- The fields are 45% of the Title column (6em-32em), so opening the form causes no sideways scroll, and ISRC/AcoustID cells stay on one line ("+1" was wrapping).
- Checked at 826px on one release. NOT RUN: real Tampermonkey.

## 2026-12-12 - v1.0.189 one account menu, fewer rows - Under construction ⚠️
- "My data" entries are inside the username menu ("Log out" last); part of the compact-header setting.
- Release page: long release-group descriptions in Credits sit behind "(…)" on the same line; "Display credits inline" is beside the "Tracklist" heading (compact-release setting).
- Open: user mentioned empty space beside the sidebar section; meaning not confirmed.
- Checked on one release, saving blocked. NOT RUN: real Tampermonkey, main page menu.

## 2026-12-12 - v1.0.190-1.0.194 - Under construction ⚠️
- Sidebar is 170px wide (was 218px).
- Header: one box for barcode, catalog number and label code ("LC 193"; 8-14 digits = barcode, else catalog number; a short number no release has = label code).
- Mixed Latin/Cyrillic (user rule): a mix can be intentional, so only point at it. Dotted red underline under the odd letters only (never a whole title or field), and nothing changes without a click. Editor button fixes release/track titles and ticks "copy title to recording" where the recording needs the same; release page link opens the editor's tracklist; recording and artist-recordings pages have a tick per title.
- Recording matcher toolbar sits inside the "Tracklist" legend (the floating `Canvas` box drew white bars under a dark theme).
- Checked on release cd2ac244 (editor, saving blocked) and one recording. NOT RUN: real Tampermonkey, any real submit, dark theme extension, mediums not loaded in the editor.

## 2026-12-12 - v1.0.195-1.0.196 - Under construction ⚠️
- Mixed letters are pointed out in any text and text field on the site (custom highlight ranges; the page's elements are not changed).
- Artist recordings and recording pages: "Fix mixed letters" lists releases and recordings with ticks: "Edit checked releases" (each editor in a new tab) or "Submit checked recordings". Other entity pages link to their edit form, which has a button after the name.
- Main page: nothing hidden, "My data" stays its own menu.
- User rule: all development on https://test.musicbrainz.org/ ; the script now matches and runs there. Modules that call https://musicbrainz.org/ws/2 by full address still read from the live site.
- Checked on the live site (saving blocked): the two lists for one artist (2 releases, 13 recordings). NOT RUN: anything on the test server (the built-in browser denies it local network access), opening the checked releases, entity edit form button, main page after the change, real Tampermonkey, any submit.

## 2026-12-12 - v1.0.197 main page left alone; no test server - Under construction ⚠️
- User: "forget about test.musicbrainz.org". The test-server support of 1.0.196 and its rule are removed.
- The main page keeps MusicBrainz's own header and menus; nothing is hidden or moved there.
- Checked on the live main page: nothing hidden, no sideways scroll. NOT RUN: real Tampermonkey.

## 2026-12-12 - v1.0.198 translated titles are not wrong recordings - Under construction ⚠️
- "Title (Translation)" fits a recording named either way ("Девочка ночь (Baby Tonight)" / "Девочка-ночь"): no tint, no sidebar entry. Words like mix, live or edit in the parentheses are not translations.
- Checked on recording d61682ba. NOT RUN: real Tampermonkey.

## 2026-12-12 - v1.0.199 lookups are reused, not repeated - Under construction ⚠️
- Apple Music album pages and album lists now share one cache, so an album already looked up as "another version" is not searched again when opened.
- "Not found" / "not linked" is kept one day on Apple Music, Spotify, Beatport and BPTopTracker (was 15 s - 30 min). Coming back to the tab asks again only after one of the script's buttons there was clicked.
- NOT RUN: any of it in a browser (the built-in browser blocks loading the local script on music.apple.com); only node --check.

## 2026-12-12 - v1.0.200 mass merge options are back - Under construction ⚠️
- 1.0.182 had cut them. Merge recordings has again: match by title / title + artist / track order with a start track, an edit note (added to the automatic one), and per pair "keep older / this one / the other" plus its own Merge (second click confirms).
- USER RULE: redesigning a tool must not drop its options.
- Checked on release e9ac79fb against aeead91c: all three modes pair as expected. NOT RUN: a real merge; real Tampermonkey.

## 2026-12-12 - v1.0.201 mass merge parity with jesus2099's 2026.11.11 - Under construction ⚠️
- Track order by default with auto start position (negative too) and shift arrows / Ctrl+Shift+arrows; Ctrl+Shift+M.
- All keep older / this / other; Merge / Unqueue / Cancel per pair; Empty queue; queue count in the tab title.
- Edit note required, Save / Load (Ctrl+S, Ctrl+O, Ctrl+Enter); edit note lists release artist and title, match mode, retry.
- Remote artist credit, same title/artist and length colours, video and pending-edit marks; link to the merge edit; rejected merges checked and tried up to 3 times; medium links; link from clipboard.
- Release group list: every release per recording with track length, position, year, other-release-group highlight.
- Kept differences: "Merge N" still skips pairs over 15 s apart; "keep" lists instead of direction arrows; rating column and AcoustID links are not hidden.
- Checked with merge requests faked (nothing sent): alignment, queue, unqueue, note required, edit note text, release group list. NOT RUN: a real merge, cancel mid-merge, rejected-merge retry, edit link, medium link, clipboard, real Tampermonkey.

## 2026-12-12 - v1.0.202 fewer false alarms, narrower date column - Under construction ⚠️
- "Fix mixed letters" lists a release for editing only when the release's own title or track titles are mixed (a recording-only mix is fixed from Recordings).
- "Pt." = "Part", "Vol." = "Volume": no tint or wrong-recording entry for them.
- Country/Date: removed MusicBrainz's own 120px minimum width.
- Checked on recordings 76d09d3f (2 releases, 1 recording) and fa7aa99e (no tint, date 84px). NOT RUN: real Tampermonkey.

## 2026-12-12 - v1.0.203 one line per row - Under construction ⚠️
- Release title, track/release artist, label and catalog number stay on one line; on tight tables the headings break and cell padding shrinks instead.
- Date and country flag never break (the flag sat low beside a two-line date).
- MusicBrainz's "Play on ListenBrainz" button is hidden.
- Checked at 826px on recording fa7aa99e: all rows 20px; the sidebar is reached by sideways scroll at that width. NOT RUN: real Tampermonkey.

## 2026-12-12 - v1.0.204 pseudo-release titles not flagged - Under construction ⚠️
- Pseudo-releases hold translated/transliterated titles: no "wrong recording" tint or scan hit by title (lengths still checked).
- Checked on release 02f6f5c7 (10 tinted before, 0 after). NOT RUN: recording-page pseudo rows, scans, real Tampermonkey.

## 2026-12-12 - v1.0.205 no Relationships column on artist Releases - Under construction ⚠️
- The column (transl-tracklisting badges) is gone from /artist/*/releases; the artist overview keeps it for release groups.
- Checked on Ruslana's Releases tab. NOT RUN: overview page after the change, real Tampermonkey.

## 2026-12-12 - v1.0.206 sidebar link icons, dates aligned - Under construction ⚠️
- Sidebar "External links" are a row of site icons; name and URL in the tooltip. House/blank icons are replaced by the site's own favicon.ico when it has one (setting "External links as site icons").
- Country/Date: country has a fixed 4em slot, so all dates start at the same spot.
- Checked on Ruslana's overview and Releases tab. NOT RUN: release / release-group sidebars, real Tampermonkey.

## 2026-12-12 - v1.0.207 "Display credits inline" left alone - Under construction ⚠️
- ToolBox no longer moves MusicBrainz's button beside the Tracklist heading.
- Syntax check only. NOT RUN: browser, real Tampermonkey.

## 2026-12-12 - v1.0.208 Fix mixed letters reads open edits - Under construction ⚠️
- A title an open edit already fixes is not offered again (release page link, recording/artist lists, own-name link, edit form and release editor buttons). Lists say "N already in open edits".
- Checked on recording 76d09d3f: all 3 items pending, and listed again with open edits faked empty. NOT RUN: editor and form buttons, artist recordings page, real Tampermonkey.

## 2026-12-12 - v1.0.209 settings on the preferences page - Under construction ⚠️
- The Tampermonkey menu has one entry, "Settings", opening /account/preferences#mbtb-settings; the "ToolBox" section there has every former menu option (sidebar ones in two columns) and saves on tick.
- Checked on a local copy of the form: 38 boxes, one menu entry, a tick saves the right key. NOT RUN: the real preferences page (test loader blocked there), real Tampermonkey.

## 2026-12-12 - v1.0.210 layout sweep - Under construction ⚠️
- Release editor: the recording's differing title/artist sits beside its field (no extra row per track); restored when the artist field re-renders; three-digit track numbers fit.
- Recording comment sits on the title line; Submit ISRCs, Scan wrong recordings and other tools work on /release/<id>/disc/<n>.
- Sidebar 200px ("Born" on one line); link logos in one line unless the table is crowded.
- Swept (with/without script) artist, release group, release, recording, work, label, area, place, event, series, cover art, disc IDs, open edits, artist edit, release editor. NOT RUN: account pages, search results, add release, relationship editor, user pages, real Tampermonkey.

## 2026-12-12 - v1.0.211 Submit ISRCs panel - Under construction ⚠️
- The site redraws the tracklist after loading and dropped the tool panels; they are now put back.
- ISRC field and button sit on the "Tracklist" line; button says how many; "green = not sent yet"; sent ones stop being green.
- NOT RUN: a real submission, the after-submit display, real Tampermonkey.
- Merge page: every merge type gets the "Same ...: links" note; an early submit waits for the data. NOT RUN: a real merge; place, series, event, area, instrument merge pages.

## 2026-12-13 - v1.0.212 mass merge duplicate check - Under construction ⚠️
- Before sending each pair, mass merge looks for an open merge edit of the two and skips it with a link.
- NOT RUN: a real merge; the site merge pages have no such check.

## 2026-12-13 - v1.0.213 duplicate check on every edit - Under construction ⚠️
- USER RULE: the duplicate edit check covers every edit.
- Release editor keeps its dialog; ToolBox tools (disambiguation, video, mixed letters, ISRCs, track lengths, alias, mass merge) skip what is already open; site forms (edit, add alias, annotation, remove, relationships, merge) say "Already pending: edit #..." beside the button, a second press sends.
- Checked with nothing sent: merge page, artist edit, release relationship editor (simulated staged row), edit preview comparison. NOT RUN: a real submit, add-alias/annotation/remove forms, cover art, entity edit-page relationship changes.

## 2026-12-13 - v1.0.214 Match by AcoustID - Under construction ⚠️
- Recordings tab: "AcoustID" button. Asks once for an AcoustID application key, then a folder; fingerprints the audio files in the page (Apple Lossless decoded by the script, other formats by the browser) and links the recordings AcoustID returns. Unclear cases get numbered links.
- Checked: fingerprints agree with Picard's fpcalc (0.01-0.06 % bit difference) on 9 ALAC files; release editor run with lookup answers built from real AcoustID data matched 4 of 9, nothing sent.
- NOT RUN: a lookup with a real key, the native folder dialog, real Tampermonkey, Firefox, a submitted release.

## 2026-12-13 - v1.0.215 move cover art, faster AcoustID - Under construction ⚠️
- Cover art tab: tick images, paste the target release, press Move twice. Each original file is uploaded to the target (types, comment kept), then its removal is entered; a file the target already has is not uploaded again; a removal already open is not entered twice.
- AcoustID fingerprinting runs in Web Workers (up to 6 at once): in a userscript sandbox the same loops were about 30 times slower.
- Recordings tab: "(add a new recording)" stays on one line.
- Checked with every write faked: moving 2 of 11 images; 9-file fingerprinting under a simulated sandbox (0.7 s).
- NOT RUN: a real upload or removal, the "target already has this file" path, real Tampermonkey, Firefox.

## 2026-12-13 - v1.0.216 wrong-link marks as stripes - Under construction ⚠️
- "Possibly wrong recording link" marks are a 4 px colored stripe on the cell, no longer a full fill (unreadable on a dark theme).
- NOT RUN: the changed script itself; the look was previewed by restyling the page.

## 2026-12-13 - v1.0.217 submit AcoustIDs - Under construction ⚠️
- "Match by AcoustID" keeps the files' fingerprints (GM value acoustid-prints, 7 days, last 10 releases).
- The saved release's page shows "Submit N AcoustIDs" beside "Tracklist" for recordings that lack the file's AcoustID. The AcoustID user key is asked once (acoustid-user-key).
- Tested on a real release page with lookup and submission faked: 4 missing found, one submit request with 4 items.
- NOT RUN: a real submission, the add-release to release-page hand-over, real Tampermonkey.

## 2026-12-13 - v1.0.218 readable matcher results - Under construction ⚠️
- AcoustID candidates are listed under "(add a new recording)": Use button, title link, length, match %, submissions. Only "Use" picks one. Replaces the numbered links.
- No "review" warning sign (Match, ISRC, AcoustID): an unmatched track says why in that line.
- NOT RUN: real Tampermonkey, real AcoustID answers.

## 2026-12-13 - v1.0.219 unlinked rows as a stripe - Under construction ⚠️
- Unlinked rows on the Recordings tab (both matchers) are marked by a 4 px orange stripe, no longer a solid orange fill.
- NOT RUN: the changed style on a page.

## 2026-12-13 - v1.0.220 edit note order - Under construction ⚠️
- mbtbNote keeps "Script:" lines at the end of the note.
- Adding a release: no "Release artist set to ..." line; with a disc ID the note starts "Release added additionally with Disc ID: <link>".

## 2026-12-13 - v1.0.221 sidebar cover art - Under construction ⚠️
- Release sidebar: the "No front cover image" box is hidden; "No images available." becomes an "Add cover art" link.
- NOT RUN: real Tampermonkey.

## 2026-12-13 - v1.0.222 Add cover art tab - Under construction ⚠️
- The release tab says "Add cover art" only when the release has no images (before: also when none was marked Front).
- NOT RUN: real Tampermonkey.

## 2026-12-13 - v1.0.223 sort cover art by type - Under construction ⚠️
- Add cover art: queued images are reordered when a type is ticked: Front, Obi, Back, Spine, Medium, Matrix/Runout, Booklet, Poster, Tray, others.
- NOT RUN: real Tampermonkey, a real upload.

## 2026-12-13 - v1.0.224 Beatport importer after their page change - Under construction ⚠️
- Beatport renamed the release fields and dropped the tracks from the page data: tracks are now read from their public track pages, found by the links on the release page.
- Release type is not prefilled (Beatport gives only a type number). Track count differences are shown.
- NOT RUN: real Tampermonkey, the Import button through to MusicBrainz, releases over 100 tracks.

## 2026-12-13 - v1.0.225 Beatport importer crashed on start - Under construction ⚠️
- __mbToolBoxClickFlag was declared inside the block that Beatport and BPTopTracker pages skip: ReferenceError, no importer at all. Moved above it.
- NOT RUN: real Tampermonkey.

## 2026-12-13 - v1.0.226 cover art order with combined types - Under construction ⚠️
- Order on Add cover art: Front, Front+Obi, Obi, Back+Obi, Back, Spine, Medium, Matrix/Runout, Booklet+Front, Booklet, Poster, Tray, others.
- NOT RUN: real Tampermonkey, a real upload.

## 2026-12-13 - v1.0.227 AcoustIDs column no longer stays empty - Under construction ⚠️
- An empty AcoustID answer was cached for a week, so IDs submitted afterwards never showed. Empty answers are now asked for again.
- NOT RUN: real Tampermonkey.

## 2026-12-14 - v1.0.228 remove ticked cover art - Under construction ⚠️
- Cover art tab: tick boxes have no text; new Remove button (press twice) enters removal edits for the ticked images. Move is unchanged.
- NOT RUN: real Tampermonkey, a real removal.

## 2026-12-14 - v1.0.229 Cover art tab alignment - Under construction ⚠️
- Tick boxes, "All", Remove, the target field and Move are centred on one line with even gaps.
- NOT RUN: real Tampermonkey, the user's dark theme.

## 2026-12-14 - v1.0.230 edit note for removing ticked cover art - Under construction ⚠️
- First press of Remove shows an optional edit note field (the Move controls hide); second press or Enter removes, Esc cancels.
- NOT RUN: real Tampermonkey, a real removal.

## 2026-12-14 - v1.0.231 Match by AcoustID reads disc images - Under construction ⚠️
- A folder may hold: a whole-disc FLAC/WAV/M4A/MP3 with a CUE (or a CUE inside the FLAC; FLAC/WAV also without any, cut by the release's track lengths), BIN/CUE, or ISO files with audio files inside.
- Not readable: APE, WavPack, DVD/SACD ISO.
- NOT RUN: real Tampermonkey, a real rip, the button in the release editor, Apple Lossless and MP3 images.

## 2026-12-14 - v1.0.232 Auto reorder cover art - Under construction ⚠️
- Reorder page: boxes grow to fit the size line, so the arrows show again.
- Cover art tab: "Auto reorder cover art" opens the reorder page sorted by type, with an edit note; Enter edit is left to the user.
- NOT RUN: real Tampermonkey, a real edit, the real logged-in page (tested on its markup rebuilt from the server template).

## 2026-12-15 - v1.0.233 Auto reorder asks for missing types first - Under construction ⚠️
- Auto reorder cover art: if images have no type, type boxes appear in their cards; a second press enters one "edit cover art" edit per image and opens the sorted reorder page (which uses those types before the archive shows them).
- NOT RUN: a real type edit (edit-cover-art form fields taken from the server source, not checked on a live page), real Tampermonkey.

## 2026-12-15 - v1.0.234 Enter edit did nothing when the open-edits check had nothing to look up - Under construction ⚠️
- The check's re-submit ran inside the first submit event and the browser ignored it (real click only). It now runs after the event. Seen on the reorder cover art page.
- NOT RUN: a real edit entered with it.

## 2026-12-15 - v1.0.235 Auto reorder reads the types from the site, not the archive - Under construction ⚠️
- The archive still showed an old type (Medium for what is now Matrix/Runout), so the order was wrong. NOT RUN: a real reorder with it.

## 2026-12-15 - v1.0.236 Removing one cover art no longer warns about removals of other images - Under construction ⚠️
- The duplicate check treated every open remove edit on the release as the same; it now needs the same image. NOT RUN: a real removal with it.

## 2026-12-15 - v1.0.237 "Already pending" shown as short plain links in one line - Under construction ⚠️
- Was a row of boxes ("edit #..."). NOT RUN: seen on a real duplicate.

## 2026-12-15 - v1.0.238 Recording matching buttons on every medium - Under construction ⚠️
- Match, ISRC, AcoustID, Auto and Unlink now sit in each medium's heading and act on that medium only (AcoustID reads that medium's disc image/files). NOT RUN: a real match on a second medium.

## 2026-12-15 - v1.0.239 Tracklist from audio files ("From files" on each medium of the Add release Tracklist tab) - Under construction ⚠️
- Fingerprints the medium's files, finds recordings through AcoustID, fills the tracks (titles, artists, lengths) and links the recordings. Files with no recording become blank tracks. NOT RUN in the real editor: parser fill, artist credit from the recording, linking.

## 2026-12-15 - v1.0.240 Tracklist tab: tags/CUE for unmatched files, and ISRC - Under construction ⚠️
- From files: tracks AcoustID did not find take title and artist from the file's tags (FLAC, ID3, M4A) or the CUE sheet. New ISRC button per medium: a pasted list of ISRCs fills the tracks from the recordings that have them, linked. NOT RUN: real files with tags, a real ISRC list in the editor.

## 2026-12-15 - v1.0.241 Tracklist tab buttons look native - Under construction ⚠️
- "Fill from files" / "Fill from ISRCs" are plain buttons like the native ones; status text normal size and capped; ISRC box says what Enter does. NOT RUN: looked at in the real editor.

- 1.0.244 (Under construction ⚠️): artists from tags were lost because they were set before the editor drew the rows; now waits 600 ms after parsing (checked live). Also: Fill from files now loads missing artist credits for found recordings, reads tags for every track (fallback to album artist, ID3v2.2). NOT RUN with real files.

- 1.0.245 (Under construction ⚠️): Fill from files sets the format to CD (id 1) when the source is an image + CUE and the format is empty. Setting formatID checked live; NOT RUN with real files.

- 1.0.246 (Under construction ⚠️): Matcher alias search (C4) is split into short batches so long alias lists no longer give HTTP 414. NOT RUN on a real release.

- 1.0.247 (Under construction ⚠️): "Fix mixed letters" no longer hides when the only open edit renames the recording, not the release track title. Filter checked against the live open-edits page; NOT RUN as an installed script.

- 1.0.248 (Under construction ⚠️): "Keep <word>" button saves a mixed-letter word as intended (GM value mbtb-mixed-keep); it is then never underlined or fixed. NOT RUN in the real editor.

- 1.0.249 (Under construction ⚠️): "Update the recording title" is ticked automatically when track and recording titles differ only in capitals/punctuation (skipped if an open recording edit covers it). NOT RUN in the real editor.

- 1.0.250 (Under construction ⚠️): in the release editor "Keep" moved from the tool button row into the track row it belongs to. Layout tried live with a stand-in button; the script itself NOT RUN there.

- 1.0.251 (Under construction ⚠️): "keep" for mixed-letter words is only a text link by the flagged word (right end of the title cell, after the name on forms); removed from button rows, row action column and the sidebar. Layout tried live with a stand-in link; script NOT RUN there.

- 1.0.252 (Under construction ⚠️): Beatport/MusicBrainz loads retry by themselves instead of asking to reload (release actions, link submission, import sources, repeatable edits, Beatport importer, MusicBrainz logo). Release actions checked on the live release page with two forced failures; other paths NOT RUN.

- 1.0.253 (Under construction ⚠️): fixes 1.0.252, where the release actions stopped with "mbtbUntil is not defined". Checked with the whole script on the live release page (Beatport answers stubbed, two forced failures).

- 1.0.254 (Under construction ⚠️): the Add release "Check recordings" warning is one short line grouped by reason; ISRCs with no recording yet are no longer listed. Text function tested in node; NOT RUN on the editor page.

- 1.0.255 (Under construction ⚠️): edit note no longer lists tracks that were not matched by ISRC. NOT RUN in the editor.

- 1.0.256 (Under construction ⚠️): release import edit notes say "Imported from <url>". NOT RUN in the editor.

- 1.0.257 (Under construction ⚠️): release actions no longer hang when Beatport lists no tracks in its data: the Beatport page saves them and MusicBrainz reads them; the status says what it is waiting for. MusicBrainz side checked live with the whole script (saved tracks faked); the save on beatport.com NOT RUN.

- 1.0.258 (Under construction ⚠️): release actions use only what the Beatport release page saves (no fetch of Beatport from MusicBrainz). Whole script run on beatport.com (14 tracks saved) and on the MusicBrainz release page with that data (17 links, 13 ISRCs, no errors); GM storage stubbed, NOT RUN under Tampermonkey.

- 1.0.259 (Under construction ⚠️): "Add medium" window has two new tabs, From files and From ISRCs (they fill the new medium; the window's Add medium button adds it). Row buttons kept. Tested in a mock of the window with jQuery UI tabs (tabs appear, Add medium enabled only after filling, ISRC path runs); real editor, real files and AcoustID NOT RUN (login needed).

- 1.0.260 (Under construction ⚠️): the "keep" exceptions for mixed letters are one line under each medium's tracklist ("Mixed letters: keep ...", undo keep), not in the track rows. Tested in a mock editor (line appears, keep/undo work, nothing in rows); NOT RUN in the real editor.

- 1.0.261 (Under construction ⚠️): "From files" (Add medium tab and Fill from files button) keeps the files' fingerprints, so the saved release page offers "Submit AcoustIDs" for added and edited releases. Syntax and scope checked only; NOT RUN with real files, the editor or acoustid.org.

- 1.0.262 (Under construction ⚠️): "No audio in that folder" now names unreadable formats (APE, WV, TTA...). APE decoding itself is NOT supported. Syntax/scope checked only.

- 1.0.263 (Under construction ⚠️): Monkey's Audio (.ape) files and APE+CUE images are read (own decoder, run in a worker, only the needed frames). Checked bit for bit against ffmpeg on a "Normal" 16-bit stereo file, and the fingerprint of a 130 s stretch equals the one from a WAV of the same audio; 14 CUE parts of a real 474 MB image fingerprinted in 30 s. Levels Fast/High/Extra high/Insane, mono, 24-bit, files before 3.98 NOT tested (the last three are refused with a message). WavPack, TTA and other formats still unreadable. Whole add-medium flow with AcoustID NOT RUN.

- 1.0.264 (Under construction ⚠️): sidebar "Submit AcoustIDs" on every release page (when logged in): pick the folder with the files, it reads them (incl. APE+CUE), asks AcoustID which recordings already have each fingerprint and submits the rest. Tested on a mock page with the real 342 MB APE image and stubbed MusicBrainz/AcoustID answers (12 files paired to 12 tracks, 12 submitted). NOT RUN: real MusicBrainz page, real AcoustID lookup/submit, Tampermonkey, folder picker on a real click.

- 1.0.265 (Under construction ⚠️): Submit AcoustIDs opens the AcoustID page where the missing key is made (new application / your API key) in a new tab. NOT RUN in Tampermonkey (syntax and scope checks only).

- 1.0.266/1.0.267 (Under construction ⚠️): Submit AcoustIDs asks for missing AcoustID keys first, then the folder; its sidebar link now sits right after Submit ISRCs (before Mark as video). NOT RUN in Tampermonkey (folder picker after Enter in the key field, and the link order on a real page, untested).

- 1.0.268 (Under construction ⚠️): kept mixed-letter words are also saved in the site's own storage (localStorage), not only Tampermonkey's, so they survive a script reinstall. Cause of the lost "Revoльvers" keep NOT confirmed. Mock test: keep, reload, stays kept. NOT RUN: real MusicBrainz.

- 1.0.269 (Under construction ⚠️): "Fill from files/ISRCs/Match by AcoustID" set the editor track parser options (numbers on, artists off, lengths on) for their own parse and restore them, because the parser follows the user's saved options and could put titles in the number column. Cause of the broken Музыка. Ру 4 tracklist NOT confirmed (what was pressed is unknown). NOT RUN: real editor.

- 1.0.270 (Under construction ⚠️): "Fix mixed letters" also appears (and fixes) when only a track artist credit name has mixed letters (the credited name changes, a linked artist stays). Mock test with a stubbed editor model: button "(1)", name fixed. NOT RUN: real editor.

- 1.0.271 (Under construction ⚠️): a pasted Apple Music artist link on artist add/edit pages gets both "purchase for download" and "streaming page" (as album links do on releases); types found by id (176/194) or by the list label; edit note line added to the artist edit note. NOT RUN anywhere (syntax and scope checks only; needs a real artist edit page).

- 1.0.272 (Under construction ⚠️): the artist/recording "Fix mixed letters" scan also looks at artist credit names: releases with a mixed track credit are listed (their editor now fixes credits, 1.0.270); recordings credited with mixed letters but in no such release are counted in the status instead of "No mixed letters". NOT RUN: syntax and scope checks only (web service shape for track credits not re-checked, server was busy).

- 1.0.273 (Under construction ⚠️): Add cover art: "⚙ Types" button beside "Select images..." opens a checklist of the 18 image types; unticked types are hidden on every queued image (and unticked if ticked), remembered. Mock page test (hide, untick, count in tooltip). NOT RUN: real Add cover art page (anchor text "Select images" and ul.cover-art-type-checkboxes assumed from the existing sort code).

- 1.0.274 (Under construction ⚠️): cover art type switch-off now goes by the type name shown on the page (not guessed ids, which hid the wrong boxes: Top/Bottom/Panel stayed), the panel lists the page's own types, hiding uses inline !important. Earlier choices reset (new storage key). Mock test incl. narrow window. NOT RUN: real Add cover art page.

- 1.0.275 (Under construction ⚠️): Add cover art hides the help paragraphs ("Select all types that apply...", "Only upload images...", both edit note advice paragraphs; the "Edit note" heading stays). Found by their opening words. Mock test only; NOT RUN on the real page (if the real text is bare text in a wrapper, it will not hide).

- 1.0.276 (Under construction ⚠️): artist recordings page: "Find duplicates" (ToolBox bar). Groups recordings by same title / shared AcoustID / shared ISRC with length within 7 s; flags conflicts: release groups where only one side has Live, DJ-mix, Remix, Demo, Mixtape/Street, Interview, Spokenword, Audio drama, Audiobook; and keywords in disambiguations (live, demo, explicit, clean, radio edit, remix, instrumental, acoustic, another version...). "Queue merge" posts the group to MusicBrainz's merge queue (no edit). Tested with a stubbed page using the real recordings/releases of the given artist (321 recordings): 46 likely, 3 doubtful groups. NOT RUN: real AcoustID answers, track_artist releases, the merge queue form, Tampermonkey.

- 1.0.277 (Under construction ⚠️): the artist "Edit" button in the release editor tracklist (MusicBrainz gives it min-width 90px) is only as wide as its text and centred, so it no longer stretches next to the track/recording difference. NOT RUN: CSS written from MusicBrainz's stylesheet source, not seen on the live page.

- 1.0.278 (Under construction ⚠️): duplicates "Queue merge" sent MBIDs, but the merge queue takes database ids, so MusicBrainz dropped them and showed Search. Ids are now looked up (/ws/js/entity) and the queue is emptied first. Version words are also read from titles (and differing brackets count), so remixes/mixes are no longer listed as likely duplicates. Mock test with stubbed pages (right ids posted). NOT RUN: real MusicBrainz merge queue.

- 1.0.279 (Under construction ⚠️): duplicates "Queue merge" left a blank tab. No blank tab is prepared any more: ids are read (progress on the button), the queue is filled with a background POST, then /recording/merge opens with GM_openInTab. Cause of the blank tab not confirmed (/ws/js/entity answers fine on the real site). Mock test only. NOT RUN: real merge queue (needs a login), Tampermonkey.

- 1.0.280 (Under construction ⚠️): duplicates "Queue merge" stuck on "Opening": the MusicBrainz retry wrapper treated an unfollowed redirect (status 0, type opaqueredirect; seen on the real site for /recording/merge and /recording/merge_queue) as no answer and repeated for ever. It is an answer now. Mock test through the wrapper. NOT RUN: logged-in merge queue, Tampermonkey.

- 1.0.281 (Under construction ⚠️): removed the edit note line "Changed: the other credits with the same name on this release to the same artist" (requested); only the Script link is added. Checked the note output with mbtbNote in Node; NOT RUN in the release editor.

- 1.0.282 (Under construction ⚠️): release editor "Fix mixed letters" (Tracklist tab) now also counts and fixes the release artist credit, not only track artists. Checked the function with stubs in Node; NOT RUN in the real release editor.

- 1.0.283 (Under construction ⚠️): mixed-letter checks cover more fields. Release editor button: disambiguation, annotation, medium titles (with keep links). Artist/recording scan: release artist credit, release disambiguation, medium titles. Release page sidebar link: also artist credits, disambiguation, medium titles. Scan helpers checked in Node; NOT RUN on real pages. Still not checked: recording disambiguations in the artist scan and editor, label names.

- 1.0.284 (Under construction ⚠️): "Fix mixed letters (N)" is also in the "Release information" heading (it was only on the Tracklist tab). Opening from the scan (?mbtb-mixed=1) now keeps clicking the Tracklist tab until it stays open, unless the user clicks or types first; why it stayed on Release information is not confirmed. Syntax check only; NOT RUN in the real release editor.

- 1.0.285 (Under construction ⚠️): releases opened from the mixed-letters scan no longer jump to the Tracklist tab; they stay on Release information, where "Fix mixed letters" fixes all fields. Syntax check only; NOT RUN in the real release editor.

- 1.0.286 (Under construction ⚠️): merge edit notes say "Merging into oldest [MBID] (ids)." again when the target is the oldest, as jesus2099's helper did. Note text tested in Node; NOT RUN on the real merge page.
- 1.0.287 (Under construction ⚠️): the "Already pending … press again" text on edit and merge forms sits after Cancel in one piece (the edit number no longer splits off) and uses the theme's text colour. Layout checked with MusicBrainz CSS on a test form; NOT RUN on the real merge page.
- 1.0.288 (Under construction ⚠️): Find duplicates never pairs a video with audio, including recordings whose open edit sets them as video; the status says how many were left out. Filter run in Node on real recordings with the open-edits page stubbed; NOT RUN logged in.
- 1.0.289 (Under construction ⚠️): the video check of Find duplicates missed recordings because /ws/js/entities answers only 25 per request (1.0.288 asked 50). Fixed block run in Node on all 349 recordings of the reported artist (open-edits pages stubbed); NOT RUN logged in.
- 1.0.290: removed the 1.0.249 auto-tick of "Update the recording title" for capital/punctuation differences; the box is left to the user ("Fix mixed letters" still ticks it for mixed letters). Syntax check only; NOT RUN in the real editor.
- 1.0.291 (Under construction ⚠️): a release page sends the missing AcoustIDs by itself when a user key is saved; the button appears only without a key or after a refusal. Tested in Node with stubs; NOT RUN against acoustid.org.