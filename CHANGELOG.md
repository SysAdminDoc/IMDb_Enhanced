# Changelog

## Unreleased

- Fixed the expanded description showing the same text more than once on some titles. Thanks to [arogl](https://github.com/arogl) for the fix ([#2](https://github.com/SysAdminDoc/IMDb_Enhanced/pull/2)).

## 2.22.0 (2026-09-05)

### Fixed

- The extension builds now ask for `unlimitedStorage`. Chrome caps `chrome.storage.local` at 10 MB without it, and the cache budget alone is 6 MB of that, so the 5,000 marks this build says it will hold could never fit: only about 573 of them, at the worst-case size the bounds allow, and the rest were refused. The permission raises no prompt, sends nothing anywhere and only stops the browser refusing writes. A test used to assert the opposite, on the reasoning that the byte budget made the permission unnecessary; that budget is a cache budget, and it is most of what the quota allowed rather than a substitute for it.
- The settings backup and restore size limits are measured in UTF-8 bytes rather than UTF-16 code units, and the limit itself is now derived in bytes too. It was built by adding character ceilings together as though they were byte ceilings, and it left out seven of the fields a mark actually carries, so a library the build's own limits permit could be refused on backup and a backup an earlier build wrote could be refused on restore.
- Settings, Data now reports what the whole store is using rather than the cache alone. The figure is read when you open the dialog, so it describes the store as it is rather than as it was when the page loaded.

### Fixed

- A score correction whose URL contains non-Latin characters is no longer stored past the length limit meant to bound it. The limit was applied to what you typed, and the address is percent-encoded afterwards, which can make it several times longer, so the ceiling the backup size is derived from described something nothing enforced. A correction that cannot fit is refused rather than trimmed, because a trimmed address points at the wrong page.
- Exporting your marks as CSV now tells you when the file is too large for this build to read back in. A library at the very top of what the storage bounds allow, five thousand titles each with a hundred logged viewings and a full note, writes about 339 MB against a 48 MB import ceiling, because each title's own fields repeat on every viewing row. An ordinary library with notes is under a megabyte and is unaffected. The export still happens; it just says what will happen if you try to import it here.
- In Windows High Contrast, a Seen mark and a Skip mark are told apart again. Both are drawn as an underline and the only difference between them was its colour, which that mode replaces, so the two looked the same while still suggesting there was something to read. They differ by the line now, dotted against wavy.
- The recovery page's primary button now has an edge you can find on a light background. It fills with the IMDb yellow and outlined itself in the same yellow, which measures 1.6:1 against a white page, so the button had no boundary at all there. It takes its outline from its own text colour instead.
- The recovery and permissions pages had control borders that were all but invisible. A button's own boundary is what tells you where the button is, and WCAG asks 3:1 of it against the surface behind: the recovery page's buttons measured 1.17:1 in dark and 1.22:1 in light, the permissions page's 1.03:1 in dark, the Reset everything button's danger border 1.29:1, and the password and backup fields 1.36:1. All of them now clear 3:1 in both schemes. The panel and status borders are unchanged, because those are decoration rather than controls.
- Three regular expressions were written with a literal backspace byte where `` was meant, so they matched nothing and the checks built on them had been passing for free. One guarded the README against naming a fixed backup size, one guarded the message catalog against the same, and the third decided which selectors the contrast gate treats as controls, which is why the border defects above went unseen.

### Added

- Settings, Data can compare two exported watchlist CSVs and list what appears on both, so two people can find something they would each watch. Both files are read on your device, neither is stored, and a file it cannot read is refused with the same message importing it would give. Titles match on IMDb id where a file carries one and on title and year where it does not.
- Settings, Data now draws a calendar of the days you watched something, a year at a time, from the dates already on your own marks. It uses the same rating colour scale you picked rather than a new one, places each day against the busiest day of that year, and states the count on every day. Nothing is fetched. A year with no dated viewings shows an empty calendar and says why.
- A media server or Servarr instance reachable over IPv6 loopback can be configured. A service bound to IPv6 only answers on `[::1]`, which was the one address the settings field refused, so the address the service itself prints was the one that would not work. Every other host is still refused, and all four places that decide whether a local request can leave now carry it, which a test enforces rather than assumes.
- The awards summary can sit beside the rating instead of most of a screen below it. IMDb already writes "Won 16 Primetime Emmys" and "58 wins & 247 nominations total" into the page; this moves them up and links to the awards tab IMDb itself pointed at. Nothing is fetched, and a title that has won nothing shows nothing rather than a badge reading zero. Off by default, under Tools.
- Your own ratings page and your own lists index now get the same treatment as any other list: private Seen and Skip marks, the filters that narrow by them, dimming for low-rated titles, Copy as CSV, the runtime total, the roulette and the multi-search.

### Changed

- Source files no longer contain raw control bytes, and the build refuses any that appear. A NUL parses and runs fine, so nothing noticed one sitting in a character class, but grep and ripgrep treat a file holding one as binary and skip it, which had quietly made six tracked files unsearchable, the shipped userscript among them.
- Testing: the calendar's episode parser is now checked against the two rows its UID depends on, an episode with no number and one with no season. `Number(null)` is 0 and passes an integer test, so without the explicit null check those arrive as zero and two of them on one show write the same UID twice, which an importer keyed on UID collapses into one event. The check was already there; nothing proved it.
- Testing: the row-integration scenarios wait for a row to actually be watched before revealing it. Registration arrives through a frame callback, so on a loaded machine the reveal could go out first, and the lookup count afterwards then read exactly like the feature deciding not to ask. That made a real failure and a timing accident indistinguishable, and cost one full run in three on a busy machine.

## 2.21.0 (2026-09-02)

### Added

- The Data page can write a calendar file of unaired episodes for the series you have watched, using air dates from TVmaze. It covers up to twenty series a run, newest first, and the file imports into any calendar that reads .ics. TVmaze's credit travels inside the file, as its licence requires. Simkl charges for this and TV Time closed in June 2026, so there was nowhere else to get it.
- The chart and episode surfaces are now rendered and measured under all five themes with marks present, rather than checked by reading the code. Every piece of injected text is held to WCAG AA against the colour actually painted behind it, and every badge is checked for staying inside its card. Nothing was found to be wrong, and the harness was proven able to find both kinds of defect before that was believed. A control lying over poster artwork is reported as unmeasurable rather than given a number computed against a background that is not there.
- Long lists are decorated in chunks rather than in one pass, so no single frame owns all the work. Measured on a 250-row chart in headless Chromium: the worst frame's script time was 31 and 33 milliseconds before and 28 and 29 after, against 23 for the same page with these features switched off entirely. So the decorators were never the 50-millisecond problem on this machine, and the change is worth about four of the ten milliseconds they add; what it buys is that the work no longer lands in one frame, which is what matters on a slower machine. A ten-row list takes the same single pass it always did.
- Testing: the CSV round trip is now checked against generated awkward values rather than hand-written examples, and a developer-run mutation check covers the rating maths, the colour ramp and the CSV writer. Writing it found one real gap, in how a title that has been voted down is told apart from one people simply disagree about.
- A title page can point out which of IMDb's More like this entries you have already seen and rated, best first, under a Because you watched heading. Nothing is fetched and nothing leaves the device: the candidates are IMDb's own list and the ratings are the ones on this machine. It needs at least three rated Seen titles and stays quiet below that, because a recommendation drawn from one film is a guess wearing a reason. Off by default, under Tools.
- The extension's recovery and permissions pages follow your system colour scheme instead of forcing dark. A system set to light, or with no preference at all, now gets a light page rather than a dark one from an extension that offers a light theme everywhere else. Every control was checked for readable contrast in both, including the focus rings, which IMDb yellow could not carry on a light background.
- A person's page says how many of their titles are in your library, counted from the rows the library badge has already answered rather than from a second round of requests. It says how many were checked, so a filmography still loading cannot look like a smaller one.
- Douban, Kinopoisk and Filmweb are available as external links under Info and research, hidden until you switch one on. All three search by title and year. Kinopoisk's route was checked in a real browser, since it bounces scripted clients to a sign-in check.
- The episode heatmap and the rating colour coding now use a scale that varies by brightness rather than from red to green. The old scale was the exact pair a red-green colour-blind viewer cannot separate, so a heatmap of a bad season came out looking like a heatmap of a good one. The traditional scale is still there under Experience if you prefer it. In Windows High Contrast the swatches now keep their colours instead of flattening to one system pair, which is safe because every one of them also shows its rating as text.
- Packaging: an `npm run build-for-amo` script that builds the Firefox add-on and nothing else, which is the script AMO's source verification looks for; the npm version the lockfile was written with is now recorded, so `npm ci` resolves the same tree everywhere; happy-dom moved to 20.13.0.
- List, cast and filmography thumbnails can be drawn at twice their usual size. It asks IMDb's image host for a larger rendering of the same picture rather than stretching the small one, and sizes the box before the file arrives so nothing on the page jumps. Off by default, under Experience.
- A Stremio link is available under Sites, hidden until you switch it on. It hands the title straight to the Stremio app, using the app's own words for a film and a series. It is the only destination allowed to use a scheme other than HTTP or HTTPS, matched as one exact template, so a link you type yourself still cannot.
- The title page can show the five Parents Guide severities: Sex & Nudity, Violence & Gore, Profanity, Alcohol, Drugs & Smoking, and Frightening & Intense Scenes. Click the Parents Guide link and they expand in place, each linking through to its own section; click again to put them away. Nothing is read until you click, and it is read from IMDb itself rather than a third party. If IMDb answers with a verification challenge instead of the guide, that is said plainly and recorded in the failure journal as a refusal rather than an outage. Off by default, under Tools.
- The settings panel has a search box. It matches a feature by its name, its description, or a keyword list written for it, and it looks across all six pages rather than the one you happen to have open, so "plex", "tomatometer" and "hotkeys" each land on the right row. Enter jumps focus to the first result; clearing the box puts the page back.
- The private marks panel sorts, filters and pages. Sort by last viewing, title or state; narrow to Seen, Skip, note-only, or just the records carrying a note; rows come a hundred at a time with a count. Every row now says when the title was last watched, or when it was marked if it never was. A store at its 5,000-record limit draws the same hundred rows as a store of ten.
- Rows in a list, chart or filmography can carry a library-status badge: in library, monitored, requested, or nothing found. It uses whichever local service you already have configured, asks about a title only once you have scrolled to its row, and asks once per title however many rows repeat it. A title you never scroll to is never looked up. The badge reports state and offers no action, because a list is the worst possible place for a stray write. Off by default, under Integrations.

## 2.20.0 (2026-09-01)

### Added

- Watchlists, lists and charts have a Copy as CSV button. It writes the rows currently on screen using IMDb's own column names, so the file goes back into IMDb and into other tools, and it says how many rows had no rating rather than reporting a count that hides them. Copying the IMDb ids is still there for feeding something that resolves them.


- The ratings tab can say when a title's votes are piled at the two ends of the scale rather than spread across it. IMDb applies a different weighting when it detects unusual rating activity and never says when, so this describes the shape of the distribution it publishes and leaves the conclusion to you. A title with an ordinary spread gets no line at all, and one whose distribution IMDb withholds gets nothing either.


- MDBList is a second place to get scores from, with a free key of your own. One call answers Rotten Tomatoes, Metacritic and Letterboxd together, and each score says when it came from there. It's asked after OMDb, so an install that already has an OMDb key keeps the answers it was getting, and nothing is contacted until a key is stored.

- The web-store build can show a Letterboxd score for the first time. That build ships no page readers and Letterboxd publishes no API, so it previously said the score was simply unavailable. With an MDBList key it now has a source, and it still never asks for access to Letterboxd itself.

### Changed

- A Letterboxd page that has changed shape now says so, instead of reporting that the film has no entry there. The two looked identical: a parser that quietly stops matching produces the same empty result as a film nobody has rated, which is how a similar extension came to show a blank rating for every film for months. When the page answers but carries none of the structure being read, the failure journal records it as a changed page and the widget says as much. An old cached score is not offered in that case, because the lookup worked and an old value would contradict it.


- A service that answers 429 is now left alone for as long as it asked, instead of being asked again for every remaining title on the page. AniList currently serves thirty requests a minute against a published ninety, and Wikimedia introduced per-minute buckets in 2026 that a browser shares with everything else on its address. The wait comes from the service's own Retry-After header, or a minute when it does not send one, and the score widget says the service asked for a pause rather than calling the score unavailable.


- A score now appears if you hold a key for either service. Rotten Tomatoes and Metacritic can be answered by OMDb or by MDBList, but the two were chained so that OMDb reporting "no key" counted as an answer: anyone holding only an MDBList key was never asked and was told to go and get an OMDb key. When neither key is present the widget names both, and a missing or rejected MDBList key now gets the same wording and the same Add key button that OMDb always had.

- Nine more sentences moved into the message catalog, including the two access lines in the settings panel that a screen reader reads out of a live region. The check meant to catch these lost track of where it was whenever it walked past a regular expression containing a bracket, which left it reporting no problems for the wrong reason.

- Two export refusals said settings were past a 4 MB limit that had become roughly 40 MB. Both name the actual size and the actual limit now.


- Every version in this changelog has a git tag now, not just the newest two. The README tells you to check out a version and rebuild it to confirm the file that ships matches its source, and that was only possible for the most recent release.

- The request integration is called Seerr now, which is what Overseerr and Jellyseerr were merged into in February 2026. Both older installs still work and the API calls are unchanged; only the wording moved, because naming two retired products reads as an integration nobody maintains.

- The README names script-manager versions that exist. It asked for "Violentmonkey 2026.7", a numbering that project has never used, so there was nothing to compare an install against. It now names Tampermonkey 5.6, Violentmonkey 2.48.0 and ScriptCat 1.4, and says why the Violentmonkey floor matters: below it, installing a script on Chrome 146 and later can take minutes.

- Deleting a title mark can be taken back. Remove on a row and Clear all both offer an Undo in the marks panel for fifteen seconds, and it restores the whole record, notes and viewing dates included. Undo after several removals puts all of them back, not just the last one.

- Clear all no longer asks for a second press five seconds after the first. A second press stopped nothing that a slip could not repeat, and it was no help at all to anyone who pressed it deliberately and meant a different row. The deletion happens at once and can be reversed instead.

### Fixed

- Importing a watchlist CSV no longer marks every title on it as seen. A file with no state column was read as a history of things watched, which is right for a ratings or diary export and exactly wrong for a watchlist: IMDb's own watchlist export has the same columns and means the opposite. A row is now read as watched only where it carries a date or a rating, and a watchlist import records the titles without marking them.


- Undoing a mark deletion no longer destroys marks that arrived after it. The offer stayed live while anything else wrote to your marks, so clearing the list, importing the titles shown on the page and then pressing Undo threw the imported ones away. Any write the panel did not make now ends the offer.

- In the extension builds a restore that storage refused was reported as a success, and the only copy of the deleted marks went with it. Storage there answers after the fact; when it says no, the undo is offered again.

- The undo survives closing and reopening settings, the message pointing at it lasts as long as the offer does, and it reports how many records came back rather than how many the list ends up holding.

- A page could no longer put its own text in front of a credential the extension attaches. Header names ignore case and a browser joins duplicates together, so a page that sent its own spelling of the name had its value read first by the service. Every spelling is dropped before the real one is written, and a credential containing a double quote is refused instead of sent.

- The check that refuses to build a worker contacting an undeclared host was reading only `https://` addresses and treating every declared host as if it covered its subdomains. Plain HTTP and a lookalike subdomain both got through it.

- A large library can be restored from its own backup again. The importer refused anything over 4 MB while a full store writes about 32 MB, so the biggest libraries backed up cleanly and were turned away at restore time with nothing to say the file was fine. The ceiling is worked out from the same limits that decide how big an export can get, and a refusal now names the size of the file and the size it can read.

- Eight sentences that were written into the code instead of the message catalog now come from it, so a translated build shows them translated. They cover the season bar's mark and clear messages, the subtitle-link copy, the copied-ID confirmations, and two of the destination-editor errors. The check that is supposed to catch this could not see them: it judged a piece of text by the characters immediately in front of it, and behind a conditional those characters are the conditional. It reads the call a sentence sits in now.

- The setting that opens phone links on the desktop site has a switch now. It was on by default, the README said you could turn it off, and there was nowhere to do it: hand-editing a settings backup and importing it was the only way. It sits under Tools. The redirect itself runs before any feature starts, on a page the feature list never reaches, which is why it is a plain control rather than one of them.

- The extension's daily update check is now declared like every other host this build can reach. It reads the published version number from GitHub once a day so the panel can say when a newer build exists, and it was the one request that appeared in no manifest and no privacy list, because GitHub answers a background worker without asking for a permission first. It is named in the provider registry and in the README now, and the build refuses to produce a worker that contacts a host nothing declares. Turning off the update notice stops the request.

- The Jellyfin library check works again on Jellyfin 12. That release stopped reading the `X-Emby-Token` header unless the server operator turns legacy authorization back on, so the check had quietly stopped finding anything. The token now travels in the `MediaBrowser` authorization scheme Jellyfin has always accepted, which older 10.x servers read as well. Emby is untouched, since it still uses the header Jellyfin retired.

- The extension's background worker now decides which header carries a stored credential, instead of taking that name from the page. Each key was already bound to the one destination it may reach; it is bound to the one header it may ride in as well, so a page that cannot read a key cannot put one into a different service's authentication scheme.

## 2.19.0 (2026-09-01)

### Fixed

- The 15 default watch buttons now use title-search routes that were exercised in a live browser with both a film and a TV series. Routes that ignored their query, opened an error page, or searched the wrong media type were removed from the defaults.

- Existing installations migrate the exact legacy default rows to the verified replacements while preserving order, colour, category, and enabled state. Homepage entries previously added from the built-in catalog are removed from the watch-button list. Other custom destinations are left alone.

- Episode pages now search for the parent series instead of an episode title that streaming catalogs rarely index. Titles with punctuation are encoded correctly for both query-string and path-based searches.

- Settings only offers Add for catalog entries with a contextual search route. Browse-only entries offer Open instead, so a homepage can no longer masquerade as a working title search.

- The destination checker now distinguishes verified search templates, browse-only destinations, and routes that answer without showing evidence that the sample title was applied.

### Verified

- The rebuilt menu produced all 15 resolved links on live IMDb pages for The Matrix, Breaking Bad, Dune: Part Two, and the Breaking Bad episode Ozymandias. Ozymandias correctly searched for Breaking Bad on every destination.

- Every default destination accepted the selected title in a live browser. The complete source, DOM, extension, store-profile, and URL-template suites passed locally.

## 2.18.0 (2026-09-01)

### Fixed

- The compact header now stays at the top of the viewport while the page scrolls. IMDb currently positions its navigation in normal document flow, so it otherwise disappears with the first screen of content.

- Score widgets now stay attached when the editorial layout is toggled, when providers finish late, and when IMDb replaces its title header during hydration. Replacement controls do not duplicate the originals. Their native row can wrap cleanly at 1024, 1280, 1440, and 1920 pixels without colliding with the quick navigation.

- Titles without artwork no longer turn the current page URL into an image request. Their empty poster slot collapses instead of leaving a blank column.

- The Wrong? panel takes keyboard focus when it opens, keeps later rating rows clear, and restores the layout when it closes. Expanded link menus use the same predictable box model and focus treatment.

- Cast and poster previews now measure their rendered size and stay inside the viewport, including near the bottom of a 1024-pixel-wide page.

- High Contrast details stack at narrow widths, Light theme TVmaze text uses a readable theme colour, and branded status text keeps enough contrast on every theme.

- The editorial Rate action now opens IMDb's own rating prompt. Showing the welcome notice clears the score rail so first-run guidance cannot overlap it.

- Seen and Skip controls, status badges, and episode badges stay pinned to IMDb poster cards even when the site's direct-child rules would otherwise put them back into normal document flow.

### Verified

- Six live title pages were captured at four desktop widths under Dark, OLED, Midnight, Light, and High Contrast, with the editorial layout both on and off. The 240 viewport captures and 60 full-page captures completed without capture errors.

- Loading, stale, unavailable, TMDB attribution, correction, trailer, link menu, image preview, first-run, marking, native rating, and unsigned watchlist handoff states were exercised in an offscreen Chromium session.

## 2.17.0 (2026-09-01)

### Fixed

- The title page no longer gains a horizontal scrollbar. The editorial surface was 100% wide plus 40px of padding on each side, so every viewport narrower than 1680px overflowed by 80px. Measured before and after: 1512px of document on a 1440px screen, now 1440.

- The quick-navigation column used to sit on top of the score rail's text between 1200px and 1600px wide. The surface now leaves room for it.

- "More watch options" rendered above the WATCH heading and the primary Watch button instead of below them. The action dock had no position in its slot, so the options section was inserted in front of it.

- The Wrong? panel opened from the wrong edge of the link, sweeping 340px across the page into the action column. It now grows from the link into the rail, and a click anywhere else closes it. Escape only ever worked while focus was inside, so a mouse user had the close button and nothing else.

- Opening settings while a Wrong? panel was up left the panel painted over the settings window. Settings now puts transient panels away first and joins the browser's top layer itself.

- Four theme tokens that never existed (`s2`, `bd`, `sf`, `tx`) were referenced in eleven places, so the watch-order section, the MovieChat board, the image preview, the update notice's hover, and the episode heatmap's season chip all drew with `undefined` colours in every theme. Each now uses the token that was meant.

- The settings scrim and the trailer backdrop were one hardcoded near-black, which read as a grey wash over the light theme. Each theme carries its own scrim now, and the two notices and the image preview take their shadow from the theme instead of a hardcoded value.

- Score widgets declared no font, so where IMDb's page font did not reach them they fell back to the browser's serif. The Wrong? link was 9px; it is 10px now.

- The switches had no edge, so an off switch on the high-contrast theme disappeared into the card. Every switch carries a 1px ring now, in the accent colour when on.

- The dots beside the settings pages were drawn in the border colour, which is invisible on every dark theme. They use the tertiary text colour now.

- Help text under each setting was the smallest text in the panel at 10px; it is 11px now. The bold lead of a callout no longer wraps mid-label, and the progress tracks on the Data page were invisible on the light theme.

- The trailer window's offline state was a bare underlined link in the middle of an empty frame. It says what happened and offers the YouTube search as a button.

- Badges on the marks review panel and the episode heatmap were pills; they sit on the same 6px radius as every other badge.

- Toasts, notices, and the recovery page title no longer use dashes to join clauses.

- The streaming widget drew JustWatch's brand yellow as text, which is about 1.6:1 against the light theme's white. It uses the theme's accent now, the same gold on dark themes and a readable amber on light.

- The two empty panels on the Data page share one treatment, and the marks panel's empty state says how to get a first mark rather than only that there are none.

- Settings buttons share one font stack and line height with the rest of the panel, show a press state, and use one disabled opacity. The CSV file picker and the notice's Dismiss button gained focus rings. The header subtitle was the last 10px line in the chrome.

## 2.16.0 (2026-09-01)

### Changed

- The source now lives as a set of modules under `src/`, one per area, and `IMDb_Enhanced.user.js` is assembled from them. Nothing about the installed file changes: the build is a byte concatenation in filename order, so it is still the same readable script with no minifier or bundler anywhere near it, and it is still committed. What changes is that a storage fix and a theme change no longer land in the same 17,000-line file. `npm test` fails if the committed script and the modules disagree in either direction.

### Fixed

- The pop-ups this script adds (the trailer window, the image preview, the extra links menu, the panel behind Wrong?, and the little save confirmation) now render in the browser's top layer, which sits above everything on the page. IMDb keeps changing which of its own elements stack over which, and every time it did, one of these could end up half-covered. Where the browser can also anchor a pop-up to the control that opened it, the placement now comes from the browser instead of from arithmetic that a scroll or a resize can date. Browsers without either feature behave exactly as they did before, and closing, Escape, and focus work the same way everywhere.

## 2.15.0 (2026-08-31)

### Security

- Site access is granted and revoked per feature from the extension's own page, reachable from the toolbar button or from the "Grant access" button beside any feature that needs it. A browser only lets an extension ask for access from one of its own pages, so the settings panel on IMDb shows the real state and sends you there rather than pretending it can ask. Each feature that is switched on but cannot reach its service now says exactly that instead of looking broken.

- The extension now asks for IMDb access and nothing else when you install it. It used to demand access to Rotten Tomatoes, Metacritic, Letterboxd, JustWatch, YouTube, Wikidata, seven ad and tracking hosts, and your own localhost, whether or not you had turned any of those features on. Each one is now requested at the moment you switch the feature on, in the smallest group that feature needs, and handed back when you switch it off. Turning off one score source keeps the shared lookup service the other two still use. If you decline, the feature stays off and says so rather than turning on and failing every request. Each setting that reaches a third party now shows which sites it uses and whether access is granted. Existing installs will need to toggle affected features once to grant them.

- On Firefox, the extension's own page now asks for consent to send page details to the score services, rather than only declaring in the manifest that it might. It is a separate control from the per-site grants because Firefox does not allow a data-collection request to be combined with any other permission, and because the consent covers the add-on rather than one feature. Chromium has no such concept, so the control simply is not there.

- The Firefox build no longer declares that it collects no data. That was true only with every optional feature off: an enabled score or availability lookup sends the title and year read from the page to a third-party service. That is now declared as optional website content, which is what it actually is.

- A backup no longer puts your API keys on the clipboard. Export settings used to include every Radarr, Sonarr, Overseerr, Plex, Jellyfin, and Emby credential in plain text, and the clipboard is readable by other pages and remembered by clipboard managers. The normal export now leaves those out and tells you which ones it left out. Restoring such a backup keeps the credentials already on that device rather than blanking them. If you do need to move them, Export with credentials asks for a passphrase and encrypts the whole backup with it (PBKDF2-SHA256 at 600,000 iterations, the current OWASP recommendation, then AES-GCM, with a fresh salt and nonce every time). Importing one asks for the passphrase as soon as it recognizes the file, and a wrong passphrase or an altered file is refused before a single setting is written.

- In the extension, your Radarr, Sonarr, Overseerr, Plex, Jellyfin, and Emby keys no longer enter the IMDb tab. The extension used to read each key out of storage inside the page and attach it to the outgoing request, which put the secret in a place any script sharing that tab could reach. The background worker now holds them. A request says which key it needs, and the worker attaches it only after confirming the destination is a local address and the name matches one of the six it knows. Because the value never comes back, the settings field cannot show it: a saved key renders as an empty box that says one is stored, and typing replaces it. Encrypted backups still carry your keys, since the extension's own page is the one place that keeps full access. The userscript build works exactly as before.

- The extension's privileged fetch no longer follows a redirect anywhere it likes. It checked the address it was asked for, then let the network take it wherever a redirect pointed, which mattered most for calls to Radarr, Sonarr, Plex, Jellyfin, and Emby: those carry your API key in a header, and a redirect would have carried the header along to whatever answered. A request holding a credential now refuses to redirect at all, every response is re-checked against the address it actually came from, and a hop between a local and a public address is rejected outright. Letterboxd's IMDb lookup, which is a genuine redirect within its own site, still works. A blocked redirect now says so rather than reading as a network error.

### Fixed

- Moving from one title to another without a page reload could show the previous title’s information for about half a second, which was long enough for a score lookup to match against the wrong year and remember that answer for a week. The page details are now re-read as soon as the address changes.

### Added

- A series page can tell you which network it airs on, or which service streams it, from TVmaze. It sits beside the scores and links back to TVmaze, which is how their licence asks to be credited. TVmaze needs no key and takes an IMDb id directly, so there is nothing to set up; grant it access when you switch it on. Films are never asked, because there is nothing to ask about.

- The streaming panel now says when a film came out digitally and on disc, for your region. IMDb does not put that anywhere near the top of a page and it is usually the thing you actually want to know. It shows when TMDB is your availability source and TMDB holds a date for your country; a film with no digital date says nothing rather than guessing from the cinema release, and it appears even when nothing is streaming it, which is when it is worth most. Series are not asked, because TMDB has no such data for one.

- Your marks can show on plain links to a title, not just on cards with a poster. Most links to a film on IMDb are ordinary text: in trivia, in plot summaries, in awards, in the body of a review. Switch this on under Features and a link to something you have marked gets a dotted underline in the mark's colour, with a tooltip saying whether you watched or skipped it, how many times, and whether you left a note. Links inside cards are left alone, because the card already says it, and a link IMDb gave its own tooltip keeps that tooltip. Off by default.

- A series page now says how much of the show you have watched. If you have marked episodes Seen, the poster carries a count, and where IMDb's own page data says how many episodes there are it reads "Seen 12 of 62". Nothing is looked up for this: the count comes from your own marks and the total from what the page already carries. Marks made from an episode's page or from the episode list record which show they belong to; marks you made before this update do not, so the count starts from what it can see.

- Watching something again is now something you can record. A Seen mark used to hold one date and marking it again just moved that date, so a rewatch erased the first time you saw it. Hover a title you have marked Seen and there's an Again button; it logs today alongside the dates already there, and the badge on the card and the row in your marks list show how many times you have seen it. Clicking it twice in a day does not count twice. A title holds a hundred dates, and past that the oldest makes room and you are told so.

- You can hide the reviews IMDb shows on a title page. It picks which ones and puts them above the fold, and that is not a choice you made, which is why IMDb has a help article for people who write in about it. Switch this on under Clean up and the review cards go; the "User reviews" heading, the count and the link through to all of them stay where they are. Off by default.

- A new install says hello once. Nothing on IMDb explains where the settings are, and an extension you loaded yourself has no store page to explain it either, so the first IMDb page you open after installing carries a short note saying the extension is running and that the gear button in the corner opens its settings. Click Dismiss or leave it, and it goes on its own after a few seconds. You will not see it again, and resetting your settings will not bring it back.

- A link shared from a phone opens the desktop site. IMDb mobile addresses land on a page this extension deliberately does not run on and that nobody chose, so opening one on a computer now takes you to the same page on the normal site, before anything is drawn. Never on a phone, where the mobile site is the right one, and there is a toggle if you prefer it left alone.

- Right-click works on gallery images again. IMDb blocks the menu there, which is why Save image as does nothing; this lets the browser show its own menu, and only over pictures, so the rest of the page behaves as IMDb intends. On by default, because a right-click that does nothing reads as breakage rather than as a choice.

- On a title Ratings tab, the comparison line now also reports the average with the 1s and the 10s left out. A review-bombed film is bombed at one end and defended at the other, and both are where a few people move an average furthest, so the middle of the audience is worth seeing on its own. It is derived from the vote counts IMDb publishes, labelled as derived, and it never replaces the rating on the page.

- Your marks can be exported as a spreadsheet, from the Data page, either to the clipboard or as a file. One pair of buttons gives you everything the extension stores against a title: the state, the title and year, genres, your score for the title, IMDb's score, the runtime, the note, and a row for every date you watched it carrying whatever you gave it that time. The other pair gives just the two columns Letterboxd imports, so the list can go with you. The downloaded file opens correctly in Excel, and anything exported reads back into the extension unchanged. Titles and notes that contain commas, quotes or line breaks survive the trip, and a title beginning with an equals sign is not handed to a spreadsheet as a formula.

- `npm run pack` builds the archives a store listing needs: a Chromium package, a Firefox package, the web-store package, a source archive for AMO, and a file of SHA-256 sums for all four. The archives are deterministic, so building the same commit twice produces the same bytes and the checksums mean something. The zip writer is part of the repository rather than a dependency.

- Watchlist streaming alerts, in the extension only and off by default. Once a day it checks part of your watchlist against the services you picked and sends one notification when something turns up. It needs a TMDB token, and the services to choose from are the ones the checks have actually seen where you are rather than a list written into the code, so the picker fills in after the first check. Notifications are asked for separately, from the extension own page, and until you allow them the check still runs quietly so that turning them on later does not bury you in months of old news.

- A franchise watch order, off by default. On a film that belongs to a series, the other films in it are listed in order with the one you are on marked, using the series own numbering where it has one and release year where it does not. It comes from Wikidata, needs no key of any kind, and asks nothing on a film that is in no series.

- A message board for the title, off by default. IMDb closed its boards in 2017; MovieChat keeps one per title, and this puts it at the bottom of the page with a line saying whose page it is. Nothing loads until you scroll to it, and if the board cannot be shown in place the section becomes a plain link to it.

- Poster and cast photo zoom, off by default. Hovering a poster or a cast photo, or tabbing to it, shows a larger version beside it; Escape closes it. The larger picture is requested at a bounded size rather than as the original file, which for some posters runs to tens of megabytes.

- Anime scores from AniList, off by default. On a title the page identifies as anime, the AniList community average appears beside the other scores. Nothing is requested for anything else: a title has to be animated and either made in Japan or keyworded as anime or manga before a lookup happens, so Pixar films and live-action Japanese films cost nothing. AniList is a public API with no key, so it works in every build including the web-store one.

- Ready for translation. Every word either build shows you now comes from one catalog: feature names and descriptions, settings copy, buttons and column headers, toasts, error messages, screen-reader labels, and the extension's own recovery and permissions pages. The extension packages carry it as a standard `_locales` file, so a translated locale installed in the browser is used, and anything a translation does not cover falls back to English. Counts have a singular and a plural form rather than a noun pasted into a sentence. Service names stay as they are, and so does the diagnostics report, which is meant to be read by whoever receives your bug report. Nothing reads differently in English today.

- Rotten Tomatoes and Metacritic scores can now come from the OMDb API with a key of your own, free for a thousand lookups a day from omdbapi.com. It matters most in the web-store build, which does not read either site's pages and so had no source for those two widgets at all; there they now work, labelled "via OMDb" with the credit its licence asks for. In the ordinary build it is optional, and used only when reading the page did not produce an answer. One lookup answers both widgets, and nothing is requested at all without a key.

- Rotten Tomatoes, Letterboxd, Metacritic, and JustWatch widgets now have a Wrong? action for a bad title match. It opens up to five year-aware candidates. The panel also accepts a trusted title URL. Marking No entry prevents later visits from retrying. The choice is stored by IMDb title and service outside the volatile score cache, and it appears in settings backups. Automatic matching can be restored at any time. The backup schema advances to 4 so an older build refuses these records instead of dropping them during import.

- The Data page now calculates personal viewing statistics from private marks and imported history without sending anything away. It shows Seen and Skip totals, dated activity by year, top genres, release decades, personal ratings compared with IMDb, known runtime, and a year review once one year has 10 dated viewings. Fresh installs get an empty state, and titles without metadata are reported as unknown rather than guessed. Metadata already visible on a title or list card is retained when the title is marked, so coverage improves during normal use.

- The Data page can now paste or upload IMDb and Letterboxd CSV exports into local Seen marks. It matches headers by name, previews valid and skipped rows before writing, handles repeated viewing dates, and merges through the existing rollback transaction. Const and imdbID map directly; Title and Year can resolve against an unambiguous title already stored on the device. The screen states plainly that this does not change IMDb Watched status or lists.

- Local mark records now use a versioned viewing-history shape with bounded dates, personal ratings, year, genres, IMDb rating, and runtime. Existing Seen timestamps migrate to one viewing event, while note and mark edits preserve imported metadata.

- Offline DOM fixtures now execute the title, ratings, episodes, person, and chart extractors under happy-dom. The title fixture also starts and stops three real page features. Selector failures name the broken selector and retain the rendered DOM for inspection, while clean checkouts without installed development packages still skip this layer safely.

- The streaming panel answers the question properly now. It tells renting and buying apart from streaming instead of running them together, so a film you can rent but not stream no longer reads as unavailable. It follows the region you set rather than always asking for the United States, on both sources. And where a title is not carried at all it says "Not streamable in GB" rather than rendering nothing, which looked like a fault.

- There is a third build now, for a web-store listing: `npm run build:store`. It ships without the default watch destinations and without the catalog they come from, and it asks for no access to services that are read by parsing their pages. Those score panels say "Not available in this build" and name which source is missing, instead of sitting there empty. Availability there comes from TMDB with your own token. It comes off the same source through the same script, so nothing else about it differs.

- Streaming availability can come from TMDB's API instead of from reading JustWatch's page. Pick the source under Ratings and paste a TMDB read token of your own, free from themoviedb.org. It resolves the title from its IMDb id rather than by matching titles, so it cannot land on the wrong film, and it reads offers for your region only. The credit TMDB and JustWatch each require is shown with the data. Choosing TMDB without a token says so and offers to take you to the setting; it never quietly reads the page instead, which would defeat the reason for choosing it. JustWatch stays the default, so nothing changes unless you switch.

- Your TMDB token is stored the way the other integration keys are, so in the extension the background holds it and the IMDb page never sees it. It is the only key that leaves your machine, and it is bound to TMDB: a request to any other address cannot ask for it, and a request to TMDB cannot ask for any other key.

### Changed

- Building now needs Node 22 or newer. Node 20 reached end of life on 30 April 2026, and the README, the package manifest, and the test that ties them together all say 22 now. Release builds are made on Node 24; the suite is verified on both.

- The documented AMO lint command names the version it was run with (`npx web-ext@10.6.0`). The validator's rules change between its own releases, so an unpinned run proves nothing repeatable. The README also no longer claims the Firefox build declares no data collection, which stopped being true when the build started declaring optional website content.

### Fixed

- The userscript build never declared OMDb or TMDB in its metadata, so a script manager blocked or prompted for every request to either. Both are declared now, and a check derives that list from the services the code actually contacts so it cannot fall behind again.

- Saving an API key now tells the settings rows to re-read what they report. Storing an OMDb key changes which services a score source contacts, and the row went on saying access was granted for the old set until the panel was closed and opened again.

- A score that came from OMDb is no longer written into the cache entry belonging to the site whose page is normally read. One failed lookup used to pin a reduced record there for a week, without the audience score, the critics consensus or the link to the page, and stopped that site being tried again in all that time.

- The web-store build no longer offers a Wrong? action on scores it matched by IMDb id. Matching by id cannot land on another film, and the search page the action would have opened is not a site that build is allowed to contact.

- The store listing description can name the sources that build actually uses. The check that stops it advertising a removed capability was judging by service rather than by capability, which had it forbidding the two score sources the build does ship, through OMDb.

- The build freshness check compares the bytes of every file in a generated package, including the background worker and the icons. It used to check only that they were present by name, so an edited worker passed.

- The README named Fmovies+ and Cineplay among the default watch destinations. Both were replaced on 31 August because they redirected onto a retired domain, so the document pointed at two sites the build deliberately dropped. The list is now derived from the code by the test suite, which fails if the two disagree.

- The generated Firefox and web-store builds are written from an empty directory, so a file an earlier build produced and this one does not can no longer travel into a package. The freshness check runs before anything is regenerated, which is the only order in which it can catch a stale or hand-edited build.

- The extension no longer keeps a second copy of every cached lookup inside the IMDb tab. The storage bridge shadowed each value so a rejected write could be undone, which roughly doubled what the page held for entries that are disposable anyway. A cache write that fails now drops the entry and the next read asks the service again. Settings and marks still roll back exactly as before.

- The web-store build carries its own listing description now. It used to reuse the full build's, which advertises score widgets and a directory of watch destinations that this build deliberately leaves out. The suite also reads the built `extension-store/` directory back and compares it with the generator, so a stale or hand-edited store build fails the tests instead of reaching a reviewer.

- In a web-store build, a feature whose source that build does not ship now says "Not available in this build" and names the missing service, instead of reporting a missing site permission and offering a Grant button that could never have worked. The other builds are unchanged.

- A rejected match correction no longer leaves the wrong match on screen in the extension. A write to extension storage is optimistic, so the panel could keep showing a correction the browser refused. The failure now clears every correction-backed cache for that title, refreshes the affected widgets, and says the previous match was restored.

- Saved Rotten Tomatoes and Letterboxd matches now trust the page where the request actually landed. A redirect to search, a listing page, or another site can no longer be parsed and cached under the saved title. Saved JustWatch matches also follow the active country instead of continuing to request the country embedded in the original URL.

- A TMDB result with no offers now keeps its source, country, regional watch link, and attribution in the cache. Reading that answer again no longer labels it as JustWatch or opens a JustWatch search. The country control remains visible for both availability sources.

- Provider HTTP errors now keep their status and response message through the shared request path. Server errors qualify for the bounded stale score fallback and are recorded as HTTP failures. Authentication refusals remain retryable instead of being cached as unavailable for 24 hours.

- The extension background worker now refuses an optional service request unless that service's host access is currently granted. A provider with a permissive CORS policy could previously answer the worker even after the user declined or removed access. The check happens before credentials are read and before any network request starts.

- Availability cache entries are now separated by source and country. Switching between TMDB and JustWatch can no longer show the other source's answer or attribution, and changing country no longer serves the previous country's providers. Old source-blind entries are ignored safely.

- TMDB availability results now open the regional TMDB watch page returned by the API. The widget used to reject that address as though it had to belong to JustWatch, then send every result to a hard-coded US search. Each source now validates its own host before the link is shown.

- CSV previews now report viewing events displaced by the 100-event per-title limit. A valid row can still update the title and rating metadata, but its history event is no longer dropped without an explicit count.

- Local genre statistics merge case variants such as `Sci-Fi` and `sci-fi`, and year-review eligibility is calculated from every activity year before the visible chart is limited to eight rows.

- The DOM fixture self-test now drives the real failure path, writes the DOM artifact it reports, and verifies that file before removing it. The suite also pins the clean skip without happy-dom, renders the fresh stats empty state, checks preview gating and local-only copy, and clicks a real collection-card mark through to stored metadata.

- A TMDB token is no longer attached to a plain HTTP request. Public service credentials now require HTTPS, while local Radarr, Sonarr, and media-server connections can still use HTTP on loopback.

- Credentialed requests refuse redirects based on the fact that the worker attached a secret, not on the header name supplied by the caller. Renaming a header can no longer turn redirect following back on.

- Extension credentials stay out of IMDb tabs even when a storage write fails and rolls back. The extension-owned recovery page still reads them for encrypted backups, and no longer mistakes its own trusted access for redaction.

- TMDB identity lookup now rejects an ambiguous response before discarding malformed candidates. Two results remain ambiguous even if only one carries a valid numeric ID.

- Two holes in the credential boundary are closed. A failed save could put a just-typed key back into the IMDb tab, because the rollback remembered the value it was supposed to keep out; it now remembers only that one is stored. And the encrypted backup had become impossible from everywhere, including the extension page that exists to make it; that page can read your keys again. A key that leaves your machine now travels only over https, and a request carrying one refuses redirects no matter what its header is called.

- When storage is full, the page no longer keeps showing a mark that was never saved. Two marks made in quick succession would both fail to save, you would be told twice that nothing was saved, and one of them would stay on screen looking Seen until you reloaded. The extension now puts the page back to what storage actually holds rather than to whatever it last tried to write.

- "Grant access" now waits for the browser to finish opening the extension page before it reports success. Promise rejections and Firefox callback errors return a bounded failure instead of leaving an unhandled worker error, including when the recovery-tab fallback fails.

- Restoring a backup no longer wipes your integration keys. An encrypted backup taken from an IMDb page carried empty values rather than your real keys, because the page deliberately cannot read them, and restoring it wrote those blanks over the working ones. Backups made from the extension's own page were always fine. An empty credential in any backup is now understood as "this backup does not carry one" rather than "clear the one you have", and the encrypted export refuses to run from a page that cannot read your keys, pointing you at the page that can.

- The plain backup names the keys it left out again, and the diagnostics report no longer tells every extension user that none of their integrations are set up. Both were asking a question the IMDb page cannot answer and reading the silence as "not configured".

- A credential you type into the settings panel no longer sits readable in that tab until you reload. Keys already stored were kept out of the page, but one entered during the session went in and stayed.

- A request the extension deliberately refuses, such as a service trying to redirect a call that carries your API key, is no longer reported as the service being unreachable. It was being treated as an outage, which meant the score widget offered last week's number and a Retry button that could only be refused again, and the specific message explaining what was blocked never reached you.

- Settings now names the service a feature contacts instead of the address it calls. It used to say a feature needed access to "backend.metacritic.com and query.wikidata.org", which reads like a fault report; it says Metacritic and Wikidata. Ad blocking asked for access to a list of Amazon tracking hosts, which sounded like the opposite of what it does, and now says it needs the ad and tracking hosts it blocks. The extension's own page, where access is actually granted, adds a plain sentence per service saying what gets sent: the title and year for a score lookup, the IMDb id for the identity lookup, and nothing at all for the hosts that are only blocked.

- The private-marks filter works on a season's episode list. Every episode row is a different kind of element than the cards the filter knew about, so the bar rendered with all four counts at zero, stayed hidden, and kept an observer running over the page for nothing. On an eight-episode season with two seen and one skipped it now reads All 8, Unseen 5, Seen 2, Skipped 1, and picking Seen leaves those two rows.

- A score source you have not granted access to no longer pretends to be a service outage. The browser refuses an ungranted request with exactly the same opaque error a dead host produces, so the widget fell back to showing last week's score with a Retry button that could never work, and the message naming the real problem was never reached. It now says the site access is not granted and offers a button that takes you to the page where you can grant it.

- Your Seen and Skip marks no longer disappear without warning in the extension. Storage there is asynchronous, so a write that failed still reported success: the page went on showing the marks as saved and a reload lost them. A failed write is now noticed, the page is corrected, and you are told.

- Undo on "Mark loaded season seen" no longer deletes marks you made after using it. It restored a copy of your whole mark list, so anything marked anywhere else while the Undo button was still showing was silently removed with no way back. It now reverts only the episodes that batch changed.

- Removing an entry from the marks list is one operation again. It used to clear the note and then the mark, so a failure in between destroyed the note and kept the mark.

- The stale-score fallback works in the userscript build at all now. A script manager reports a failed request with its own response object, which carries no error text, so every provider outage came back unclassified and the fallback never fired. It had been extension-only without anyone noticing.

- A lookup that runs out of time is reported as a timeout rather than as a cancelled request, so a slow provider gets the same cached-score fallback an unreachable one does.

- The extension's cache no longer keeps filling after it runs out of room. The recovery that frees space matched on a key name the extension never sends, so it could not run in the one build with a fixed 10 MB limit.

- The Rotten Tomatoes widget shows the audience score again, next to the critics score. It was being looked for under a field name Rotten Tomatoes does not use, so it had never actually appeared. The widget was already built to display it. Where a title's structured data carries no critics score, that now comes from the same place rather than the widget giving up.

- When a score service cannot be reached, the last score it gave is shown with the date it was cached and a Retry button, instead of the widget going blank. This only happens when the lookup could not reach the service at all: if it answered and had nothing, or answered with something that did not match the title, no old value is shown, because that would contradict what the service just said. A cached fallback is never older than the cache's own 30-day ceiling, and refreshing successfully replaces it.

- The trailer window can be closed from the keyboard once you are inside the video player. The player is a YouTube page embedded in the dialog, and a page cannot see key presses that happen inside another site's embed, so Escape stopped working there and Tab could strand you. Tabbing out of the player in either direction now lands on the close button, which closes the dialog and returns you to the Trailer button you came from. No second close control was added; the existing one is simply reachable now.

- The lookup cache can no longer outgrow the storage it lives in. Its 120-entry by 256 KiB limits allowed roughly 30 MB of cached scores while a Chromium extension gets 10 MB for everything it stores, so a heavy browsing session could fill the quota and quietly stop saving lookups. The cache now measures itself in real encoded bytes, holds a 6 MB ceiling, and drops least-recently-read entries as it fills. Settings, private marks, and integration credentials are never eviction candidates. If storage is full anyway, you get a message pointing at Data → Clear cache instead of silence, and the Data page shows what the cache is using.

### Added

- The extension's toolbar button now opens a settings recovery page instead of doing nothing. Backup, restore, reset, and diagnostics used to live only inside the panel injected into IMDb pages, which is exactly what stops working when site access is revoked or IMDb changes its markup. The recovery page runs on the extension's own origin, so it works regardless: it shows the version, which hosts are actually granted, how many marks and cached lookups you have, and it can copy a backup, restore one, or reset everything. A reset there can be undone. Firefox opens its permissions popup from the toolbar rather than the page, so that popup links to it.

- Userscript managers get the same escape hatch through their extension menu: open settings, copy a backup, restore one, and reset with an undo command. All of it uses the same code the settings panel does.

- Title pages get a private note field. Type and it saves itself on that device, up to 500 characters, and the note shows in Data → Private title marks alongside whatever Seen or Skip mark the title has. A note can stand on its own without marking anything, marking or unmarking a title leaves its note alone, and clearing both removes the entry entirely. Notes go into a backup and come back from one. They are never sent anywhere, and they are deliberately kept out of the diagnostics report, which is the one thing you are invited to paste in public.

- An optional setting fades the artwork of titles rated below a threshold you pick, on lists, charts, and search results. Only the picture fades: titles, scores, and controls stay at full contrast, hovering or tabbing to a card restores it, and forced-colours mode is left alone. Titles with no rating yet are never faded, since they are unrated rather than poorly rated. Off by default.

- Lists, charts, watchlists, search results, and filmographies get a Private marks filter: All, Unseen, Seen, Skipped, each with a count. It works on what is already on the page, so it makes no request and does not reorder anything: filtering the Top 250 to unseen leaves them in chart order. Counts and filtering update as more rows load and as you mark things, and the arrow keys move through the options. It appears only when private marks are switched on.

- Every episode on an episode list gets a subtitle link, and one button copies them all for the loaded season as a tab-separated list you can paste anywhere. Each link goes straight to that episode by its own IMDb id, so nothing has to be searched for, and they are ordinary links: the extension never contacts the subtitle service itself.

- Episode lists show how far through the loaded season you are, link to the next episode you have not marked, and can mark or clear that whole season in one step with an undo beside it. IMDb renders one season at a time, so the counts and the buttons both say "loaded" and nothing is fetched to fill in the rest. Clearing a season leaves any notes on those episodes alone, and if the 5,000-mark limit prevents part of a batch from being stored it says how many rather than reporting success.

- A "Pick something" button on watchlists, lists, and charts chooses one title at random, highlights it, and scrolls to it. It never opens anything, because the point is to help you decide rather than decide for you. By default it skips titles you have already marked Seen or Skipped, and it says so when there is nothing left to pick.

- Watchlists, lists, and charts show how long everything on them would take to watch. The IMDb Top 250 comes to 548:08. The total recounts as more rows load, and when some rows have no runtime listed it says how many rather than quietly reporting a smaller number: a chart of TV series, where IMDb lists no runtime at all, says so instead of showing zero.

- Data → Failure journal keeps the last 20 feature failures across reloads, so an intermittent problem is visible instead of vanishing when you refresh. Each entry says when it happened, which feature, what kind of page, and what category of failure, in plain words. It records the category rather than the error text on purpose, so a title you were looking at, a lookup address, or an API key a local service echoed back has no way to end up in it. You can copy it into a bug report or clear it.

- The Sites page carries a built-in catalog of every streaming destination listed on the FMHY video wiki: 208 sites in the six groups that wiki uses, filterable by name or address, each one click to add. An added entry becomes an ordinary editable row, and anything already in your list reads as Added rather than offering a duplicate. Site lists now hold 250 destinations instead of 50, so the whole catalog fits at once if you want it.

### Changed

- The default watch destinations are rebuilt from the FMHY wiki's starred picks, and every one of them ships with a working search route rather than a bare homepage: Rive, Cinejoy, Movy, Flixer, CorsFlix, ShuttleTV, Z-Stream, Aether, 1Shows, CinemaOS, HydraHD, CineStream, Bingr, LookMovie2, and Cine.su. Each route was checked against the live site while preparing this release. Two entries the wiki lists were dropped after that check found them redirecting onto Cineby's domain, which is closing: both answered normally, so only following the redirect showed it. Your own edits are untouched; only the defaults changed.

### Removed

- Cineby is gone. It announced its shutdown for the end of August 2026, and its entry needed a special case no other destination did: because the site had no searchable URL, opening it stored the title locally and a second content script filled Cineby's own search box on arrival. That whole path is retired, along with the host permission, the page match, and the settings copy explaining it. A settings migration deletes the stored preference, any pending handoff, and Cineby rows in a saved site list, and strips the retired transport flag from rows that survive.

## 2.14.0 (2026-08-15)

### Added

- Title pages link to the Parents Guide alongside Cast & crew, User reviews and Trivia. The content-rating chip beside the title was already read from that page's link; this exposes the detail behind it.

- An optional "Expand truncated summaries" toggle (Tools → Layout) releases IMDb's line clamp so long biographies and summaries read in full without a per-block click. Measured on a person page: 384px of hidden biography becomes visible. Scoped to IMDb's own overflow component, so card titles keep the two-line clamp that holds their layout. Off by default.

- The Ratings tab now compares IMDb's displayed rating with the unweighted mean of the raw votes and says which way the weighting leans. IMDb publishes the unweighted figure there in small type and draws no comparison; a wide gap is the clearest public signal that a title's votes were pushed. It uses the distribution already on the page and makes no request. Toggle: Ratings → Score sources.

### Removed

- The standalone vote-distribution chart is retired. It rendered on title pages, and IMDb no longer publishes the distribution there. A check on 2026-08-15 found that no script on a title page carries it, so the widget had been shipping enabled while drawing nothing. IMDb draws its own chart on the Ratings tab, where the data moved, so a replacement would only have duplicated it. Its stored preference is removed automatically by a settings migration rather than left behind.

### Fixed

- The rating distribution is found again on pages that publish it. IMDb's ratings payload is a ~736 KB application-data blob and the distribution sits deeper in it than the parser's traversal budget reached, so it read as absent; the one array is now sliced out by key under its own bound.

- Extension builds now notice when a newer version has been published and say so, once, with a link and a Dismiss button. An unpacked extension has no way to update itself and Chrome only permits off-store hosting on Linux, so this is the only available mitigation. It reads the published version at most once a day, sends nothing about you, fails silently offline, and can be turned off under Settings → Data → Updates. The userscript build omits it entirely because it updates through its manager.

## 2.13.0 (2026-08-15)

### Added

- README documents the project's trust posture: no telemetry, no runtime dependencies, no remote code, unminified source, and local-only storage. It states exactly which cross-origin lookups happen and why, and explains how to verify that a shipped build matches its tag. A test fails if a dependency is ever added, so the claims cannot quietly go stale.

- Windows High Contrast and "increase contrast" are honoured. Forced colours previously removed the focus rings entirely and left rating colours to be substituted arbitrarily; controls now keep a system-coloured outline, heatmap and rating chips stay legible with a visible border, and a request for more contrast replaces the translucent surfaces with opaque ones.

- Settings now carry a schema version, with one ordered place for future migrations to live. Backups record the schema they were written against, and a backup from a newer version is refused with an explanation instead of being partially applied. Previously, an unrecognized shape would have been quietly replaced by its default.

- The Ratings tab of a TV series now colour-grades IMDb's own season-by-episode grid and adds a season-average strip and a colour key. IMDb renders the whole series in one table but leaves every cell the same colour; this needs no network request at all. Series pages gain a "Ratings Grid" quick link to it. Toggle: Tools -> TV.

- One shared suite (`npm test`) now checks the GM API contract against both implementations: the userscript manager and the generated MV3 bridge. Four shipped defects came from the bridge quietly dropping a guarantee while every test stayed green; each of those four now fails the suite if reintroduced.

### Added

- Settings → Data can copy a diagnostics report for bug reports. It carries the version, build target, page path, active features, and recent feature failures. It never carries credentials, marked titles, or the page query string. Nothing is transmitted; the report only reaches the clipboard.

### Fixed

- Rotten Tomatoes, Letterboxd and Metacritic results are announced to screen readers when they arrive, and each widget reports itself busy while loading. The widgets are rebuilt in place as results land, so a region inside them could never have spoken; announcements now come from one region created before any lookup starts.
- Collapsible section toggles say which region they control, and the section navigator is a single stop in the tab order with arrow-key movement and a current-section marker, instead of one tab stop per section.

- The Firefox build is now verified from the files it actually ships rather than from a manifest computed during the test run, and `npm test` builds it. Nothing previously read that directory, so a stale build and a broken generator looked identical without rebuilding by hand.

- A feature that fails while a page loads now says so once, instead of reporting only to the browser console and leaving a silently missing feature. IMDb changes its markup without notice, so this is the expected failure rather than an exceptional one.
- The cached-lookup count is available outside the settings panel, so the diagnostics report states it instead of reporting it as unavailable.

- Title pages keep a working "Add to watchlist" action when IMDb renders in a translated language. IMDb began machine-translating page copy in 2026, and the control was located by its English label. Hindi, for example, renders "वॉचलिस्ट में जोड़ें". The button found nothing there, and the default editorial layout hid IMDb's own hero, leaving those users with no way to add a title. Native controls are now resolved by test id.

## 2.12.0 (2026-08-15)

### Fixed

- Toggling Spoiler blur now blurs or reveals episode synopses immediately instead of waiting for a reload.
- A title containing a rating word, such as "PG: Psycho Goreman", no longer reports a fabricated certificate. Certifications come from the element IMDb publishes them in, and are omitted when there is none.
- Long synopses end on a word boundary with an ellipsis rather than being cut mid-word, and an ellipsized title exposes its full text on hover.
- The list-page search buttons, Servarr actions, "More watch options" disclosure, and saved-mark Open links use the same focus ring as every other control.
- Feature descriptions on the Experience page are available to screen readers and as tooltips again; they were hidden outright to keep the cards dense.
- The Firefox build no longer assumes browser APIs return promises. Gecko's `chrome.*` alias is callback-style, so the storage preload and the ad-rule sync could fail there; both now use the callback form both engines accept.
- Dropped the `www.metacritic.com` host permission and proxy entry, which nothing ever requested. Lookups go to `backend.metacritic.com`.
- Extension build: IMDb no longer flashes its ad placeholders and default light chrome before the extension's styles load. The bridge has to await browser storage, which pushed everything past first paint; the anti-flash rules now ship as a stylesheet the browser applies synchronously, gated by an attribute cleared as soon as settings are known (or by a timeout, so a storage failure can never leave the page hidden).
- The editorial title layout keeps IMDb's own hero video. Hiding the native hero removed the player from the page entirely; it is now re-homed into the rebuilt surface and handed back when the layout is turned off.
- Editing a destination in Settings → Sites no longer writes to storage on every keystroke. Typing a 14-character name committed 14 full-list writes; it now commits one, and blurring the field still saves immediately.
- Toast messages are announced reliably by screen readers. Each toast used to insert a brand-new live region, which assistive technology may not read; there is now one region, created up front, whose text changes.
- Storage, clipboard, and local-service messages name the right host for the build you are running instead of always pointing at a userscript manager.
- People who have died no longer get a current age next to their birth date. The check for a death looked at only the first 200,000 characters of the page's embedded data and ignored the death date IMDb already renders.
- "Top rated episodes" no longer picks up recommendation and shoveler cards. The fallback used to find an episode's card accepted any list item, including ones that merely carry a rating.
- Hiding a watch destination now also removes it from the "Search all on" bar on watchlist, list, and chart pages.
- The section navigator's Overview entry scrolls to the editorial title surface when that layout is on. It previously targeted the hidden native hero and did nothing.
- Title pages keep their Rate and Add to watchlist controls when Watch buttons are turned off or every watch destination is hidden. The editorial layout hides IMDb's own hero, but the stand-ins for those controls belonged to the watch-destination feature, so switching it off left the page with no way to rate a title or add it to a watchlist.
- Hardened the theme shell against running before the document root exists, which threw at document-start and aborted the rest of the script.
- The person-age addition on name pages now has a toggle, under Tools → People. It shipped enabled with no way to turn it off short of editing storage by hand.
- Settings → Sites: destination rows put the Purpose and URL template fields under the wrong column headers, which also squeezed the long URL template into the narrow track meant for the category selector.
- Extension build: a rejected storage write is no longer silently discarded. Quota or permission failures now reach the "Save failed" state and the settings-import rollback instead of leaving the UI reporting "Saved".
- Extension build: a refused clipboard write is reported instead of announcing a successful copy.
- Extension build: cross-origin lookups can validate the URL they were actually redirected to again. The bridge exposed the resolved address under a name none of the five consumers read, so each fell back to the pre-redirect guess.
- The Overseerr/Jellyseerr Request button works. Its request body was serialized twice, so the instance received a JSON string where it expected an object and rejected every request.
- Extension build: private Seen/Skip marks are no longer lost when two IMDb tabs are open. The extension mirrored browser storage once at page load and never updated it, so the second tab to save a mark overwrote whatever the first had added. The mirror now follows storage for the life of the page, which also stops a consumed Cineby handoff from blocking later Cineby links in the tab that opened it.

### Changed

- Renamed the research region from "Where to watch" to "Reviews & research", which is what it contains. The watch destinations sit beside it.
- Collapsible sections only give a containing block to the sections they decorate, instead of every section on the page.
- Media-server status pills derive their colours from the active theme instead of fixed values, and stylesheets for two replaced components were removed.
- Dynamic ad rules are now removed across a reserved id band, so a rule dropped in a future release cannot linger on existing installs.
- `npm version` stages the README badge it rewrites, and version sync fails loudly instead of reporting success when a string no longer matches.

## 2.11.0 (2026-08-14)

### Added

- Extended themes, cleanup, and layout options to IMDb's search, advanced-search, and homepage routes, which previously lost every enhancement mid-navigation.
- Person pages now show a living person's current age beside their birth date, computed from data already on the page. IMDb prints the age at death itself, so those pages are left alone.
- Added Overseerr and Jellyseerr as a request backend. Configure the instance under Integrations and title pages gain a Request button that reports whether a title is already available, processing, or requested; your instance resolves the IMDb ID, so no third-party API key is involved.
- Radarr, Sonarr, and Overseerr buttons now read as a state machine with add, pending, requested, processing, and in-library states. Colour appears on the border and a status dot rather than the label, and accessible names change with the state.
- Rotten Tomatoes and Metacritic lookups now resolve the exact page through Wikidata's published IMDb-to-service identifier mapping, skipping title search and its ranking guesswork. Titles without a mapping keep using the existing validated search path, and every result is still checked for matching title, media type, and year before it is shown.
- Private Seen/Skip marks now decorate title cards on charts, lists, watchlists, person filmographies, episode lists, and search results instead of title pages alone.
- Added a Firefox build (`npm run build:firefox`) with an event-page background, a stable add-on id, and a toolbar popup that requests the site access Firefox withholds until you approve it. The build passes `web-ext lint` with no errors.
- Added a one-way import that turns the IMDb Watched titles visible on the current page into private local Seen marks, keeping any mark you already made.

### Changed

- Private mark controls and badges now step aside on cards where IMDb draws its own Watched control, so the native account action stays clickable.
- Documented the Chromium "Allow User Scripts" toggle that Manifest V3 requires before any userscript manager can run, including the outdated "Developer mode" banner Tampermonkey still shows on Chrome 138+.

## 2.10.6 (2026-08-14)

### Fixed

- Repaired dark-theme inheritance across IMDb's native cast, user-list, poll, recommendation, and sidebar cards so dark surfaces no longer carry black text or white tiles.

## 2.10.5 (2026-08-14)

### Fixed

- Tuned dark-theme hero scrims and stopped multiplying poster artwork into the canvas, keeping OLED genuinely black without erasing the title artwork.

## 2.10.4 (2026-08-14)

### Fixed

- Raised the editorial title surface above IMDb's native backdrop layer so title content is not covered by a full-page blur.

## 2.10.3 (2026-08-14)

### Changed

- Disabled plot and episode-synopsis blur in the default experience; both remain available as explicit settings.

## 2.10.2 (2026-08-14)

### Added

- Added a gold-and-black IMDb Enhanced film-frame icon in Chromium’s standard toolbar and extension sizes.

## 2.10.1 (2026-08-14)

### Fixed

- Prevented title-surface hydration from continuously rewriting identical synopsis content and stalling IMDb pages.

## 2.10.0 (2026-08-14)

### Fixed

- Repaired title-page layout failures that could collapse the watch panel, wrap titles one character at a time, and overlap score or external-link content.
- Added a dedicated poster-led editorial title surface with reserved action, rating, and research regions that remains stable while IMDb hydrates the page.
- Rehomed existing native rating data and configurable title tools into the new surface without removing the underlying IMDb actions.

## 2.9.0 (2026-08-14)

### Changed

- Reimagined the IMDb title surface around an editorial hero hierarchy with a calmer score rail, readable section navigator, and a compact two-column action area.
- Replaced the equal-weight watch-site button wall with one primary Watch destination and an accessible More watch options disclosure; all configured destinations remain editable and functional.
- Added a categorized Where to watch and research surface for reviews, availability, trailers, and research links, plus a committed visual reference for the selected editorial direction.

## 2.8.0 (2026-08-14)

### Added

- Added six ImageGen design references for the settings menu and carried the same premium, decluttered visual system through Experience, Ratings, Tools, Sites, Integrations, and Data.

### Changed

- Widened and rebalanced the settings workspace with a quieter header, compact navigation markers, pill toggles, stronger grouping, and more readable spacing.
- Reworked destination editing into a labeled table surface so visibility, purpose, URL templates, color, ordering, and removal are visible at once.

## 2.7.0 (2026-08-14)

### Added

- Added a reproducible Chromium Manifest V3 extension build with extension storage, background cross-origin requests, and dynamic ad-request rules alongside the existing userscript.
- Added category-aware destination metadata for Watch, Reviews & ratings, Availability, Trailers & video, Info & research, and Other.
- Added show/hide controls, compact ordering controls, and category selectors to both editable site lists; enabled destinations now render in purpose-grouped title-page sections.
- Added UFlix, FlixMomo, Movies2Watch, WatchLuna, and 1Movies to the default watch destinations and refreshed the LookMovie label to LookMovie2.

### Changed

- Reworked the Sites settings page into a single, more readable editor surface with visible-count badges and a focus-preserving curation workflow for adding, editing, hiding, moving, resetting, and removing destinations.
- Grouped external title links by purpose so review, availability, trailer, and research actions are easier to scan without changing their privacy-preserving outbound behavior.

## 2.6.0 (2026-08-13)

### Added

- Redesigned the complete desktop settings workspace into six accessible destinations: Experience, Ratings, Tools, Sites, Integrations, and Data.
- Added automatic-save feedback, keyboard-driven vertical tabs, focus containment, validated JSON import, editable local title marks, rating previews, and tabbed local-service configuration; the closed dialog is removed from the keyboard tab order.
- Added early, scoped ad-request cancellation for userscript managers that expose `GM_webRequest`, plus current IMDb ad-shell, sticky-placement, and tracking-pixel suppression at `document-start`.
- Added regression coverage for request rules, document-start style attachment, route-scoped features, canonical title links, current external routes, preserved IMDb controls/media, and the settings information architecture.

### Changed

- Scoped the userscript to desktop IMDb routes and made feature activation route-aware across title, localized title/name, person, episode-list, list/watchlist, and chart pages.
- Updated Cineby search handoff for its current root-page search UI and replaced retired Trakt IMDb links with the current app search route.
- Increased the desktop settings canvas and reorganized all controls around task-oriented navigation while preserving existing setting keys and defaults.

### Fixed

- Prevented `document-start` style injection from failing before a style host exists.
- Preserved IMDb's hero trailer player, sign-in/account menu, favorite-person controls, consent boundaries, and legal footer during cleanup and theming.
- Prevented title tools from appearing on person and collection surfaces, restored cleanup on those routes, and kept SPA reinitialization idempotent.
- Prevented watched marks from decorating showtime and nested non-title links.
- Prevented built-in URL templates from duplicating the `tt` prefix in IMDb identifiers.
- Made text and site-editor changes persist immediately and refresh dependent features only after committed changes.
- Removed the unreliable background favicon probe that contacted every watch-site origin and could treat DNS or TLS failures as healthy; stale probe data is cleaned up automatically.
- Kept the last valid custom-site list while incomplete URLs are edited, added a visible invalid state, completed nested-tab Home/End behavior, and restored IMDb's prior scroll-lock style when settings close.
- Cancelled pending DOM and visibility observers during route teardown, aborted route-owned request handles where supported, guarded delayed feature and service callbacks by route generation, and prevented stale score responses from rendering after navigation.
- Waited for the current rating surface before rendering cached scores and kept third-party rating/availability requests lazy until that surface is near the viewport.
- Caught both synchronous and asynchronous feature-start failures; settings-triggered failures now surface a recovery toast instead of remaining console-only.
- Replaced third-party score-response HTML interpolation with safe DOM construction, numeric checks, bounded text attributes, and HTTPS domain allowlists for Letterboxd, Metacritic, and JustWatch links; custom site templates now reject embedded URL credentials.
- Replaced the timer-driven list multi-search popup loop, which browsers block after the first tab, with an accessible 20-title link queue, explicit new-tab labels, one-click Open next progress, copy-all, and Cineby-aware title copying.
- Applied the operating system's reduced-motion preference to every enhancement, including quick navigation and keyboard scrolling, and removed an unsupported WCAG conformance claim from theme documentation.
- Made settings imports transactional: all fields are normalized before persistence, invalid/unknown fields are counted, partial storage failures roll back prior values, and local-service URLs reject remote or credential-bearing origins in both imports and direct editing.
- Made Cineby title handoffs timestamped, single-use, and bounded to ten minutes; the target page now waits for a visible search control and discards failed handoffs instead of unexpectedly filling a future visit.
- Completed the trailer dialog lifecycle with focus containment/restoration, explicit expanded state, page-scroll restoration, an accessible visible label and loading status, and guards against late lookup results after close or navigation.
- Completed keyboard semantics for secondary interactions: the expanded-links menu now supports disclosure and roving-focus keys, watched/skip controls expose and toggle pressed state, and plot/episode spoilers reveal with Enter or Space while cleaning up only their own state.
- Bounded local marks to the newest 5,000 entries, cached the normalized mark index for constant-time card updates, limited continuous DOM observation to added subtrees with a burst fallback, and made cache writes non-fatal while enforcing the 120-entry cap during long SPA sessions.
- Moved Plex access tokens from query strings into request headers so credentials do not enter URLs or URL-bearing logs, and normalized legacy Servarr profile values to positive integers before use.
- Moved remembered section-collapse state into the normal settings schema so full exports actually include it, with automatic migration and cleanup of the nine legacy per-section storage keys.
- Restored the documented full-settings reset as an accessible two-step inline recovery flow; it covers every schema key, clearly warns that marks and credentials will be cleared, and reuses transactional rollback on storage failure.
- Replaced Rotten Tomatoes' obsolete unscoped first-score search regex with parsing of current semantic result rows and exact normalized title/media-type plus one-year-tolerant release matching; matched score links now open the validated result page.
- Replaced Metacritic's first-result assumption with exact normalized title, movie/show type, and one-year-tolerant release matching against the current result payload; malformed critic/user score ranges are discarded before caching.
- Guarded JustWatch availability against guessed-slug and first-link mismatches by validating detail-page JSON-LD identity and selecting current semantic search rows only when title, movie/show type, and release year agree.
- Removed a generated IMDb class dependency and a negative-margin poster-title hack from the wider-layout option so upstream class churn cannot widen unrelated elements or overlap adjacent card content.
- Added per-feature lifecycle generations so an async callback started before a quick off/on toggle or settings refresh cannot become current again and render duplicate or stale controls on the same route.
- Kept focus inside the trailer dialog even when keyboard navigation exits the cross-origin player frame, and restored plot/episode text to its original non-button semantics immediately after a one-way spoiler reveal.
- Tightened third-party title identity matching so year-qualified IMDb titles reject score or streaming candidates with no release year, while canonical title comparison now tolerates accent variants such as `Amélie`/`Amelie`.
- Made IMDb title-data extraction skip malformed and unrelated JSON-LD blocks, recognize explicit miniseries schema, and bounded the scan; runtime host checks now require the exact matched IMDb or Cineby hostname instead of substring trust.
- Bounded and validated rating-histogram discovery, normalized it to a stable 1 to 10 distribution, waited for the live rating surface before rendering, and exposed each vote bucket to assistive technology.
- Removed speculative Rotten Tomatoes slug probes in favor of one identity-bound semantic search; its canonical detail page is fetched only for richer data and must independently pass JSON-LD title/type/year, score-range, and trusted-link validation.
- Validated Letterboxd's IMDb-ID response against movie title/year JSON-LD and canonical `/film/` links, and now rechecks Rotten Tomatoes, Letterboxd, and Metacritic score ranges when rendering cached data.
- Versioned the lookup-cache schema so entries created before the new cross-site identity contracts are discarded and lazily refetched instead of remaining trusted for their old TTL.
- Removed CineVids from fresh default watch-site lists after repeated direct HTTPS checks timed out while every other generated default destination returned successfully; existing customized lists remain untouched.
- Hid Letterboxd and the expanded Movie Sites group on TV titles after its current IMDb series route returned “ID Not found”; switched TMDB to its cross-media search and removed the movie-only suffix from Wikipedia queries.
- Refreshed expanded destinations by moving AllMovie to HTTPS, replacing Metacritic's 404 search path, removing the DNS-dead YTS entry, and dropping the unused OpenSubtitles cross-origin request permission.
- Prevented optional single-key shortcuts from reacting to Ctrl/Command/Alt combinations, key repeats, handled events, or keys intended for the trailer/settings dialogs.
- Replaced recursive JustWatch provider discovery with a bounded iterative scan that deduplicates and caps provider names before rendering.
- Added a one-minute self-release to offscreen lazy score observers so title pages no longer retain dormant visibility work for an entire long-lived SPA session.
- Restored IMDb's native “Add title to another list” control, which had been incorrectly hidden by the IMDbPro-upsell cleanup option despite being a signed-in watchlist/list action.
- Rejected query strings and fragments in local integration base URLs so tokens cannot be accidentally persisted or propagated through configured Radarr, Sonarr, Plex, Jellyfin, or Emby URLs.
- Recaptured focus if it leaves the open settings dialog through browser or assistive-technology navigation, completing containment beyond first/last Tab wrapping.
- Scoped YouTube trailer selection to real video-result titles matching the IMDb title, release-year context, and trailer/teaser intent instead of autoplaying the first video ID anywhere in the search payload; prior trailer caches are invalidated.
- Made legacy collapsed-section migration unconditional and write-first, so backups/resets see the preference even when the feature is disabled and a failed schema write cannot delete the only durable copy.
- Canonicalized every JSON export through the current import schema, including legacy watched marks, migrated collapse state, normalized site lists, local URLs, and safe profile IDs, so generated backups are guaranteed to be fully re-importable.
- Required Servarr lookup/add and local media-library fallback matches to respect IMDb provider IDs plus exact title/year identity, preventing first-result and same-title-remake false positives; missing years no longer match year-qualified titles.
- Cancelled route-owned Servarr lookups and prevented a completed lookup from starting an add request or updating controls after the user navigates to another IMDb title.
- Preserved IMDb's search-suggestion live region, which had been incorrectly hidden as an app banner and could silence result-count feedback for screen-reader users.
- Bound Cineby's controlled-input search handoff to its exact visible URL, so editing that settings row to another site no longer keeps an invisible Cineby-only action.
- Derived Letterboxd's movie-only scope from its visible domain, so replacing that editable row no longer leaves the new destination silently hidden on TV pages.
- Decoupled the trailer and expanded-links controls from the external-links bar, so toggling that separate setting no longer removes still-enabled tools; the expanded menu can now stand alone.
- Made Add in the custom-site editors create a focused unsaved draft with real placeholders instead of immediately publishing a fake “New site” link to Example.com.
- Prevented poster-only links from consuming a title ID before list multi-search reaches the corresponding text link, restoring titles that were silently omitted from generated queues.
- Removed IMDb chart/list ordinal prefixes such as “17.” from multi-search title queries so destinations receive the actual title.
- Removed the obsolete Sonarr language-profile field and payload property; current Sonarr manages language through quality-profile custom formats, and the userscript now cleans the orphaned legacy setting.
- Stopped blank or invalid Radarr/Sonarr quality-profile fields from silently falling back to profile 1; incomplete integrations now remain inactive until their visible configuration is valid.
- Added a five-second, two-action confirmation state before clearing every saved title mark, preventing an irreversible one-click loss without using a blocking browser dialog.
- Cancelled reset/import subflows whenever settings close and cleared pasted backup JSON from the page, so a later reopen cannot resume a stale destructive state or retain copied credentials.
- Routed every copy/export action through one guarded clipboard boundary, replacing false success feedback with actionable permission errors when a userscript manager rejects the write.
- Repainted all feature-local theme styles in place instead of restarting feature lifecycles, preventing theme changes from repeating Servarr/media work, dropping list queues, or leaving stale-color controls.
- Moved quick navigation, collapsible controls, top-episode panels, and TV links from hard-coded dark colors onto the active theme tokens, including visible keyboard focus and tooltips in Light and High Contrast.
- Exposed the section navigator as a named landmark with real jump buttons, and moved collapse controls to the start of each section's tab order to match their visual position.
- Bounded local Servarr and media-server result/provider scans, and reduced untrusted local-service errors to concise plain text before placing them in toasts or tooltips.
- Kept plot-reveal instructions sharp instead of blurring their own prompt, and moved spoiler/subtitle surfaces onto the active theme tokens for readable Light and High Contrast states.
- Kept enabled ad-request rules and the zero-gap shell stylesheet active across IMDb SPA route teardown instead of briefly unregistering both before the next route initialized.
- Rejected credential-bearing URLs at the third-party response-link boundary even when their HTTPS hostname is otherwise trusted.
- Tightened trailer identity matching so short or shared titles such as “It” and “Alien” cannot autoplay a longer, different movie merely because its video title contains the IMDb title as a phrase.
- Extended list, chart, and watchlist tools to IMDb's live locale-prefixed desktop routes instead of matching only their unprefixed English URLs.
- Distinguished private Seen/Skip marks from IMDb's newer account-based Watched feature in settings, badges, accessible names, and save feedback without changing existing local mark data.
- Raised secondary and tertiary text contrast across Dark, OLED, Midnight, and Light themes so settings help, status labels, metadata, and integration notes remain readable on raised surfaces.
- Replaced fixed gray and whole-widget opacity on unavailable score links with the active theme's readable secondary text token.
- Bounded IMDb JSON-LD traversal plus YouTube, Rotten Tomatoes, Letterboxd, Metacritic, and JustWatch response scans so unexpectedly large pages cannot grow parser queues or candidate work without limit.
- Kept rating, private-mark, watch-site, and external-link labels readable by choosing contrast-safe badge foregrounds and using tested theme text tokens instead of deriving text from arbitrary brand colors.
- Clarified that the IMDbPro cleanup preserves native list controls and that the modern skin follows the selected theme rather than always applying a dark surface.
- Applied the same finite script and provider budgets to JustWatch availability extraction after identity validation, including its meta-description fallback.
- Rebuilt settings chrome cleanly across IMDb SPA routes, removing panel-owned document listeners and timers while restoring page scroll if navigation occurs with settings open.
- Rejected oversized remote HTML/JSON-LD and local service JSON/XML before regex, JSON, or DOM parsing, complementing candidate limits with an actual input-size boundary.
- Limited private-mark fading to poster imagery and replaced whole-row opacity on opened list-search links with semantic surfaces/text, keeping interactive labels at the theme contrast target.
- Rejected custom URL templates with unknown/malformed tokens or placeholders in the destination authority, preventing typos from silently disappearing and IMDb page text from choosing the outbound origin.
- Capped editable destination lists at 50 and URL templates at 4,096 characters across runtime, import, and settings UI; non-canonical backslash-style HTTP URLs are also rejected.
- Qualified the Tools shortcut legend as optional instead of presenting disabled-by-default keys as immediately active, and aligned the README with the private Seen/Skip terminology.
- Announced automatic-save feedback through a polite status region and removed the settings dialog's duplicate page-level main landmark.
- Exposed import/reset disclosure state to assistive technology and made cache clearing report read failures, partial deletion, and the actual remaining count instead of always claiming an empty cache.
- Made ordinary preference, integration, destination, title-mark, collapse-state, and theme writes visibly fail-safe: controls no longer claim or render saved state after userscript storage rejects a write, and two-key theme changes roll back atomically.
- Replaced the single-option Cineby host selector with accurate handoff guidance; the editable watch-site row remains the real destination control.
- Restored destination rows after failed Remove or Reset writes and stopped reporting storage failures as URL-validation errors.
- Raised the bounded settings-import path from 100 KB to 4 MB so a supported 5,000-mark/100-destination export remains re-importable, and made export read/size failures explicit.
- Bounded IMDb histogram discovery by script count, script size, queue growth, and node count before parsing embedded application data.
- Prevented Cineby links from opening an unprepared destination when the one-time title handoff cannot be stored; title-page and both list-queue paths now explain the storage failure.
- Kept a visible, announced “Save failed” state after storage errors and surfaced feature refresh failures instead of leaving the settings header or rebuilt controls looking successful.
- Made transactional import/theme rollback restore previously absent storage keys as absent instead of materializing default-valued keys during recovery.
- Removed the unused `GM_addStyle` grant now that all styles use the userscript's guarded document-start style host.
- Kept IMDb theme repainting and operating-system theme listeners off Cineby's handoff-only page, preventing a later system-theme change from injecting IMDb presentation styles into the destination site.
- Made all shared cross-origin requests anonymous so public score, availability, trailer, and token-authenticated local-service lookups do not send destination cookies.
- Revalidated cached YouTube video IDs at both cache-read and embed boundaries so malformed local cache data cannot alter the trailer embed path.
- Announced asynchronous Servarr and media-server state, exposed pending adds as busy, and kept each button's accessible name aligned with its visible Adding, Added, or In Library state.
- Grouped every repeated destination-editor row under a name that follows its edits, and enforced the same name/URL length limits in the visible inputs as in storage.
- Unified cache-read and garbage-collection validation so malformed, overlong, expired, or future-dated cache envelopes are removed instead of bypassing expiry through invalid metadata.
- Suppressed both opener access and IMDb referrer data on every enhancement-created new-tab handoff, including configurable destinations and fallback searches.
- Prevented rapid or cross-tab Cineby actions from overwriting a title handoff that has not yet been consumed, with distinct guidance for a pending tab versus storage failure.
- Canonicalized imported title marks through the runtime schema, retaining legacy string marks while enforcing the 160-character title bound and neutralizing invalid or future timestamps.
- Refreshed private marks from userscript storage immediately before each individual write so a tab no longer overwrites marks saved by another open IMDb tab from a stale in-memory snapshot.
- Capped each persisted lookup-cache envelope at 256 KiB, discarding oversized stored values before parsing and refusing oversized writes before they consume userscript storage.
- Bounded title-year extraction to the first 50 structured release events and 100 inline release links, avoiding full traversal of oversized page-provided collections while retaining primary publication dates first.
- Matched integration text, credential, folder, and localhost URL controls to the 4,096-character settings schema; runtime configuration now also rejects legacy remote URLs and bounds directly edited stored credentials.
- Centralized private-mark normalization behind a 10,000-record scan budget and 5,000-record retained limit, so reads, writes, and imports no longer materialize every directly edited storage entry before pruning.
- Cleaned up the current feature generation when synchronous or asynchronous startup fails, while preventing a late rejection from tearing down a newer refresh of the same feature.
- Bounded JSON-LD type, keyword, and genre classification before title/media detection, closing nested-array scan gaps left after the broader structured-data traversal limit.
- Reworked collection-page title discovery to stop after 5,000 inspected links, with the multi-search path ending as soon as its 20-title queue is full instead of materializing every title anchor first.
- Revalidated cached JustWatch provider lists at render time, inspecting at most 50 primitive labels, bounding each to 120 characters, and replacing repeated linear duplicate scans with a normalized set.
- Hardened local-integration request guards to require credential-free HTTP(S) localhost base URLs without query/fragment state, and rejected API header credentials containing control characters across UI, import, and runtime reads.
- Improved destination-list editing with live count announcements, remove labels that follow the edited site name, focus recovery after successful or rolled-back removal, and explicit removal feedback.
- Applied the same finite JSON-LD type-list classification used for IMDb data to Rotten Tomatoes, Letterboxd, and JustWatch detail parsing.
- Normalized Servarr add payload construction, limiting Sonarr lookup results to 500 object-valued seasons and refusing array-valued `addOptions` before request bodies are assembled.
- Bounded lookup identity titles and provider-ID text before Unicode/regex normalization, and changed Plex XML extraction to iterate only the first 100 items and 32 GUIDs without full intermediate arrays.

## 2.5.1 (2026-08-12)

- Drained the active roadmap while preserving the single-file userscript and version-only npm lifecycle.

## 2.5.0 (2026-06-27)

### Added
- **Plex/Jellyfin/Emby library indicator**: Optional local media server checks show whether the current IMDb title already exists in configured Plex, Jellyfin, or Emby libraries.
- **Media server settings**: Added localhost-only URL/token fields for Plex and URL/API key fields for Jellyfin and Emby.
- **Greasy Fork guardrail tests**: Smoke tests now prevent wildcard `@connect`, external executable metadata, dynamic script creation, `eval`, `new Function`, and confirmation dialogs from returning.

### Changed
- Settings reset and title-mark clearing now execute immediately with toast feedback instead of confirmation dialogs.

## 2.4.0 (2026-06-20)

### Added
- **Streaming site refresh**: Replaced 4 dead default sites (Popcorn, XPrime, Aether, Rive) with 7 verified working sites (StreamXTV, LookMovie, CineVids, CinemaOS, LivNet, Flixer, Cine.su). Retained Fmovies+.
- **Cineby domain update**: Migrated from dead cineby.sc/gd/app domains to cineby.at.
- **Radarr/Sonarr library status indicator**: Green dot and "In Library" label when a title already exists in your Radarr or Sonarr library.
- **RT consensus on hover**: Hovering the Rotten Tomatoes score shows the critics consensus text as a tooltip.
- **Site health-check**: Watch site buttons automatically probe each domain and visually mute dead sites with strikethrough and "(offline)" label. Results cached for 6 hours.
- **Inline rating histogram**: Compact 1-10 vote distribution bar chart beside the IMDb rating, extracted from page data.
- **List multi-search**: "Search All On" bar on watchlist, custom list, and chart pages opens each title on a selected streaming site with rate limiting.
- **List/chart page support**: Extended @match to include /list/* and /chart/* URLs.

### Changed
- Test harness updated to match current metadata expectations (update channel, dead domain checks, version sync).

## 2.3.1

- Trailer popover with YouTube search.
- Watchlist batch IMDb ID copy.
- Granular media type detection (movie/series/episode/miniseries/short).
- Direct Trakt IMDb URLs.
- Keyboard shortcut collision cleanup.

## 2.3.0

- JustWatch streaming availability.
- Light and high contrast themes.
- Local watched/skip marks.
- Servarr (Radarr/Sonarr) quick-add.
- Cache garbage collection.
- Cineby host preference.
- RT slug broadening.
- Mobile match scoping.

## 2.2.0

- Title stack consolidation.
- Letterboxd inline scores.
- Configurable link lists.
- TV episode tools.
- Resilient title-year parsing.

## 2.1.0

- Dead update metadata removed.
- `@connect *` removed (explicit whitelist).
- Subscene replaced with OpenSubtitles.
- Unavailable score caching.
- SPA route re-initialization.

## 2.0.0

- Initial public release with theme system, rating aggregation, page cleanup, and configurable link sites.

## Roadmap archive (2026-08-10, ROADMAP.md)

<details>
<summary>Original roadmap snapshot</summary>

```markdown
# IMDb Enhanced Roadmap

Research context lives in [RESEARCH.md](RESEARCH.md).
Blocked items live in [Roadmap_Blocked.md](Roadmap_Blocked.md).

## Active Constraints

- Live IMDb selector behavior needs manual browser validation because
  non-browser fetches can hit bot verification.
- Keep the single-file userscript simple. The build step (`npm version`)
  only syncs versions. It does not bundle or transpile.

## Open Work

No actionable items remain. Blocked items are tracked in
[Roadmap_Blocked.md](Roadmap_Blocked.md).
```

</details>
