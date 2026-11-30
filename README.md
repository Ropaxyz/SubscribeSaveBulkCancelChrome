# Amazon Bulk Cancel for Subscribe & Save

A Chrome and Microsoft Edge extension (Manifest V3) that adds a small draggable panel to Amazon Subscribe & Save pages so you can **cancel many subscriptions in one go**, with a live progress bar and parallel cancellation workers (hidden iframes that drive Amazon's normal cancel flow on your behalf).

Nothing leaves your browser. The extension only runs on your Subscribe & Save pages and only acts after you click **Cancel selected**.

## Install

| Browser | Install | Source |
| --- | --- | --- |
| **Chrome / Edge** | [Chrome Web Store - Amazon Bulk Cancel for Subscribe & Save](https://chromewebstore.google.com/detail/amazon-bulk-cancel-for-su/gojcechafebfbidedlleegdcpcalmcbg) | [Ropaxyz/SubscribeSaveBulkCancelChrome](https://github.com/Ropaxyz/SubscribeSaveBulkCancelChrome) (this repo) |
| **Firefox** | [addons.mozilla.org - Amazon Subscribe and Save - Bulk Cancel](https://addons.mozilla.org/en-GB/firefox/addon/amazon-bulk-cancel/) | [Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save](https://github.com/Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save) |

**There is a separate Firefox build.** This repository is the **Chromium** one, so if you are on
Firefox, use the Firefox links above rather than forking this code - the two builds are
maintained in parallel and each is packaged for its own store.

## Features

- Draggable panel injected on supported Subscribe & Save pages; it remembers where
  you put it and can be minimised to its title bar (which still shows the count)
- Per-item overlay checkboxes (with **Select all** / **Clear**)
- **Cancel selected** asks once more ("Click again to cancel 12 subscriptions")
  before anything is cancelled
- **Queue N not loaded yet** - include subscriptions Amazon has not rendered yet (the hub
  page only draws the first batch of tiles, the rest are paginated in). This and
  **Load all items** only appear when there is something left to load.
- The log names products ("Pepsi Max Cola ... - cancelled") instead of raw ids
- Failures stay on screen: if anything was not cancelled the page does not
  auto-refresh, the failed items stay ticked, and **Retry N not cancelled** runs just those
- An Amazon error page instead of the cancel form fails within seconds (after trying
  the alternate cancel page) instead of waiting out the timeout
- Works on a single delivery's page too ("Arriving 21 December"). Those product tiles
  carry no subscription id, so the extension reads your subscription list and matches
  each product by name, delivery address and "N units every X". Anything it cannot
  match with certainty (two different subscriptions that look identical) is left
  without a checkbox rather than guessed, and the log says which.
- Selected / cancelling / cancelled / not cancelled tiles get a rounded outline that
  follows Amazon's card, plus a small status badge
- On a page with no subscriptions at all the panel just says so and links to your
  subscriptions
- Parallel cancellations (1-8, default 3)
- Live progress: `done / running / queued / failed` plus a bar
- **Fast, evidence-based results.** A cancellation is confirmed by the strongest
  signal available, in this order: Amazon's own success redirect, the confirm
  form disappearing after the click, or - if the page never says anything -
  a re-read of your subscription list a few seconds after the click. That last
  check is the same thing your cancellation email tells you, and it is what stops
  items sitting in "running" for the whole timeout.
- **Stop** button to abort cleanly mid-run
- **Auto-retry** for occasional timeouts (0-3 attempts)
- **Stuck after** quiet window adjustable 10-60 s (an item is only abandoned if it
  reports no progress for that long; it is not a total time limit)
- Cancelled items stay faded across the post-run refresh (24 h cache, scoped to the Amazon site you're on)
  - a faded card is still selectable: tick it to re-arm it, which clears it from that cache
- Auto-refreshes at the end when everything was cancelled (with a click-to-skip countdown)
- Settings (parallel / stuck-after / retries / verify) are remembered per browser
- Toolbar icon opens your Amazon Subscribe & Save page (region follows the active tab when possible)

## Supported pages

- Amazon UK - `amazon.co.uk/auto-deliveries` and Subscribe & Save manager pages
- Amazon US - `amazon.com/...`
- Amazon DE - `amazon.de/...`

See `manifest.json` for the exact match patterns.

Both Subscribe & Save layouts are supported:

- the current "hub" page, where subscriptions are a grid of tiles whose only
  identifier is inside `data-edit-url="...subscriptionId=SNST0_..."`
- the older list page, where each item is a `.subscription-card-item` block with
  a `data-subscription-id` attribute

## Install the latest code (unpacked, for testing)

This repository is 26.1.0 (the store build lags it), so to try the current version:

### Google Chrome

1. Open `chrome://extensions`
2. Enable **Developer mode** (top right)
3. Click **Load unpacked**
4. Select this project folder (the one containing `manifest.json`)

### Microsoft Edge

1. Open `edge://extensions`
2. Enable **Developer mode** (left sidebar)
3. Click **Load unpacked**
4. Select this project folder

The unpacked extension stays installed until you remove it. Pin the toolbar icon for quick access. For normal use, install the [store version](https://chromewebstore.google.com/detail/amazon-bulk-cancel-for-su/gojcechafebfbidedlleegdcpcalmcbg).

## How to use

1. Open your Amazon Subscribe & Save page (`amazon.co.uk/auto-deliveries`, etc.), or click the extension icon to open it
2. Click **Load all items** to expand pagination (optional; only shown when there is more to load)
3. Tick the items you want to cancel - or click **Select all**
   - For subscriptions that are not on screen yet, click **+ Queue N not loaded yet**.
     They are counted as `Selected (+n queued)` and sent through the normal cancel
     flow once you run the batch.
4. (Optional) Open **Settings** in the panel and adjust **Parallel** / **Stuck after** / **Retries** / **Verify**
5. Click **Cancel selected**, then click it again to confirm
6. Watch the run: the bar fills as items settle, the striped bar means work is in
   flight, and the line under it names what each hidden page is doing
   (`opening cancel page -> clicking confirm -> cancelled`). Click **Stop** at any time to abort.
7. If everything was cancelled, the page auto-refreshes after 6 seconds (click the green
   button to refresh immediately). If anything failed, the page stays put, the log says
   which items and why, and **Retry N not cancelled** tries just those again.

## Notes & limitations

- The extension is **user-triggered**. It does nothing until you click **Cancel selected**.
- **+ Queue N not loaded yet** only adds ids Amazon has already published on the
  page; it never guesses. The list is remembered for one hour (per Amazon site) so it
  survives a pagination re-render, then expires.
- **Stuck after** is a quiet window, not a total limit: an item is only abandoned if it
  reports no progress for that long. A page that keeps reporting progress is never cut off.
- **Verify** re-reads your subscription list once per item, a few seconds after the
  confirm click. It costs one extra page load per confirmed item and is what makes
  results appear in ~5 s instead of waiting out the timeout. Turn it off in Settings
  if you would rather not have that request.
- Lower **Parallel** if Amazon throttles you. 1-3 is safe; 5+ is aggressive and can cause timeouts.
- Amazon occasionally changes its cancel-page layout. If items get cancelled on Amazon's side but the panel doesn't mark them done, please open an issue with the region you're on (UK/US/DE).

## Power-user tips

A small debug hook is exposed on the page for advanced users:

- `__bulkCancel.prefs.diagnostic = true` - turn on verbose console + status-box logging for the next run.
- `__bulkCancel.clearCompletedCache()` - clear the local "already cancelled" cache so previously-cancelled items aren't auto-faded.
- `__bulkCancel.state` - read-only inspection of in-flight workers, completed IDs, etc.

## Development

Before loading the extension, run the pre-flight check:

```
node tools/check-content-script.js
```

It compiles the content script the way a browser does. `node --check` is **not**
enough: the stylesheet lives in a template literal, and a stray backtick inside a
CSS comment closes it early - Node parses the result as a tagged template while
the browser refuses to run the whole file, so the panel appears but nothing works.

It also fails if any shipped file gains a UTF-8 BOM or a non-ASCII character.
That is not pedantry: the status log once went through a UTF-8/cp1252 round trip
and every emoji in it rendered as mojibake, which is why the panel text is
deliberately plain ASCII.

Note that `manifest.json` has no `browser_specific_settings` block here: that key
is Firefox-only (Chrome and Edge ignore it). It lives in the Firefox repo's
manifest.

### Keeping the two builds in step

There is a parallel Firefox build at [Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save](https://github.com/Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save).
The two `content-script.js` files are meant to stay identical - only the manifests,
the browser-specific bits and the version numbers differ. Fixes to the Amazon page
scraping or the cancel flow usually apply to both, so when you change
`content-script.js` here, please mirror it there.

## Privacy

No analytics, no telemetry, no external network calls. See [PRIVACY.md](PRIVACY.md).

## License

MIT. See [LICENSE](LICENSE).
