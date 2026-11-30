<p align="center">
  <img src="icons/icon-128.png" width="96" alt="Amazon Bulk Cancel icon" />
</p>

<h1 align="center">Amazon Bulk Cancel for Subscribe &amp; Save</h1>

<p align="center">
  <strong>Clear a long Subscribe &amp; Save list in one batch.</strong><br />
  A draggable panel that cancels the subscriptions you tick, with live progress,
  retries and a stop button.
</p>

<p align="center">
  Amazon UK &middot; US &middot; Germany &nbsp;|&nbsp; Chrome &amp; Edge &nbsp;|&nbsp; Manifest V3
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/amazon-bulk-cancel-for-su/gojcechafebfbidedlleegdcpcalmcbg">
    <img src="https://img.shields.io/badge/Chrome_Web_Store-Install-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Install from the Chrome Web Store" />
  </a>
  <a href="https://github.com/Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save">
    <img src="https://img.shields.io/badge/Firefox_build-Repository-orange?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firefox build repository" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-26.1.0-blue" alt="Version 26.1.0" />
  <img src="https://img.shields.io/badge/permissions-none-brightgreen" alt="No permissions requested" />
  <img src="https://img.shields.io/badge/telemetry-none-brightgreen" alt="No telemetry" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue" alt="MIT licence" /></a>
</p>

<p align="center">
  <img src="docs/screenshot-progress.png" width="900" alt="The panel during a batch: 10 of 12 cancelled, live done/running/queued/failed counters and a Stop button" />
  <br />
  <sub>Mid-batch against the bundled mock server: 10 of 12 cancelled, 2 in flight.</sub>
</p>

## What it does

Amazon lists Subscribe &amp; Save subscriptions a page at a time and makes you cancel
them one by one. This extension puts a panel on those pages instead: tick what you
want gone, confirm once, and it drives Amazon's normal cancellation flow in parallel
while you watch a live progress bar.

Nothing leaves your browser, and nothing happens until you press the button twice.

## At a glance

| | |
| --- | --- |
| **Version** | 26.1.0 |
| **Browsers** | Chrome and Edge (Manifest V3) |
| **Amazon regions** | UK, US, Germany |
| **Permissions** | None - no API permissions, no host permissions |
| **Data collected** | None |
| **Licence** | MIT |

## Features

- **Click-again confirmation.** Nothing is cancelled until you click
  **Cancel selected** and then confirm with a second click.
- **Live progress** - `done / running / queued / failed` counters plus a progress bar,
  with a line naming what each hidden page is doing.
- **Parallel cancellations** (1-8, default 3) so a long list does not crawl.
- **Retry just the failures.** If anything was not cancelled the page does not
  auto-refresh, the failed items stay ticked, and **Retry N not cancelled** runs
  only those.
- **Fast, evidence-based results.** A cancellation is confirmed by the strongest
  signal Amazon gives back, in this order: its own success redirect, the confirm
  form disappearing after the click, or - if the page never says anything - a re-read
  of your subscription list a few seconds after the click. That is why results appear
  in seconds instead of leaving items in "running" until the timeout expires.
- **Queue N not loaded yet.** Include subscriptions Amazon has not drawn on the page
  yet, so a paginated list can be cleared in one batch. It never guesses: only ids
  Amazon has already published are queued.
- **Load all items** and **Queue** only appear when there is actually something left
  to load.
- **The log names products** ("Kallo Organic Rice Cakes ... - cancelled") rather than
  raw subscription ids.
- **Fails fast on error pages.** If Amazon serves an error page instead of the cancel
  form, the item fails within seconds - after trying the alternate cancel page -
  instead of waiting out the timeout.
- **Works on a single delivery's page too** ("Arriving 21 December"). Those product
  tiles carry no subscription id, so the list is read and each product is matched by
  name, delivery address and cadence. Anything it cannot match with certainty (two
  subscriptions that look identical) gets no checkbox rather than a wrong guess.
- **Visible state on the page.** Selected, cancelling, cancelled and not-cancelled
  cards get an outline that follows Amazon's card, plus a small status badge.
- **Panel remembers where you dragged it** and minimises to its title bar, which still
  shows the count.
- **Cancelled items stay faded** across the post-run refresh (24 h, per Amazon site).
  A faded card is still selectable - tick it to re-arm it.
- **Stop** aborts a run at any point.
- **Settings are remembered** per browser.
- **Toolbar button** opens your Subscribe &amp; Save page in one click.
- **A page with no subscriptions** just says so and links you to them.

## Settings

Panel &rarr; **Settings**:

| Setting | Default | Range | What it does |
| --- | --- | --- | --- |
| **Parallel** | 3 | 1-8 | How many cancel pages are open at once. |
| **Stuck after** | 20 s | 10-60 s | Quiet window before an item is abandoned. Not a total time limit - a page that keeps reporting progress is never cut off. |
| **Retries** | 1 | 0-3 | Extra attempts after an item times out. |
| **Verify** | on | on / off | Re-reads your list once per confirmed item, a few seconds after the click. Costs one page load per item and is what makes results appear in ~5 s. |

## Install

| Browser | Store | Source |
| --- | --- | --- |
| **Chrome / Edge** | [Chrome Web Store](https://chromewebstore.google.com/detail/amazon-bulk-cancel-for-su/gojcechafebfbidedlleegdcpcalmcbg) | this repository |
| **Firefox** | [addons.mozilla.org](https://addons.mozilla.org/en-GB/firefox/addon/amazon-bulk-cancel/) | [Firefox repository](https://github.com/Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save) |

**This is the Chromium build.** The two builds are maintained in parallel and each is
packaged for its own store, so use the Firefox repository if you are on Firefox rather
than forking this code.

### Try the latest code (unpacked)

The store build lags this repository. To run what is here:

1. Open `chrome://extensions` (or `edge://extensions`)
2. Enable **Developer mode**
3. Click **Load unpacked** and pick this folder (the one with `manifest.json`)

The unpacked extension stays installed until you remove it. Pin the toolbar icon for
quick access.

## How it works

The panel reads the subscription ids Amazon has already published in the page DOM, then
for each selected item it loads that subscription's own cancel page in a hidden
same-origin iframe, clicks the confirm control, and watches for one of the confirmation
signals. Progress, retries and verification all run from the page you are already on.

<p align="center">
  <img src="docs/screenshot-confirm.png" width="820" alt="Twelve subscriptions selected, with the panel asking for a second click to confirm" />
  <br />
  <sub>The second click is what starts a batch.</sub>
</p>

<details>
<summary>Under the hood (for reviewers and the curious)</summary>

- Both Subscribe &amp; Save layouts are supported: the current hub grid, whose tiles
  only expose the id inside `data-edit-url="...subscriptionId=SNST0_..."`, and the older
  list page, where each item is a `.subscription-card-item` with a
  `data-subscription-id` attribute.
- `all_frames` is enabled in `manifest.json` because the cancel pages load in hidden
  same-origin iframes and the confirm click has to happen inside that frame. The frame
  name carries the subscription id, so the worker is still recognised after Amazon
  redirects following a cancel.
- The extension requests **no** browser API permissions and **no** host permissions.
  There is no storage permission: settings and two short-lived caches (24 h for
  cancelled ids, 1 h for queued ids) live in the page's own `localStorage` on the
  Amazon origin.
- The only network requests are same-origin `fetch` calls to your own
  `/auto-deliveries` page, with `credentials: 'same-origin'`. One finds subscriptions
  that are not rendered yet; the other checks whether an item is still listed after a
  cancel. There are no third-party requests, no analytics, no telemetry and no remote
  code.
- If Amazon serves a CAPTCHA or a sign-in page, the item is reported as unconfirmed
  rather than retried indefinitely.

</details>

## Privacy

No analytics, no telemetry, no ads, no external servers and no remote code. The
extension only runs on the Subscribe &amp; Save pages listed in `manifest.json` and only
acts after you click **Cancel selected** and confirm. See [PRIVACY.md](PRIVACY.md).

## Notes &amp; limitations

- **User-triggered.** Nothing is cancelled until you click **Cancel selected** and
  confirm.
- **Queue** only adds ids Amazon has already published; it never guesses. The list is
  remembered for one hour (per Amazon site) so it survives a pagination re-render.
- **Lower Parallel if Amazon throttles you.** 1-3 is safe; 5+ is aggressive and can
  cause timeouts.
- **Verify** costs one extra page load per confirmed item. Turn it off in Settings if
  you would rather not have that request.
- **Amazon changes its layout occasionally.** If items get cancelled on Amazon's side
  but the panel does not mark them done, please open an issue with your region.

## Power-user tips

A small debug hook is exposed on the page:

- `__bulkCancel.prefs.diagnostic = true` - verbose console and status-box logging for
  the next run.
- `__bulkCancel.clearCompletedCache()` - clear the local "already cancelled" cache so
  previously cancelled items are no longer faded.
- `__bulkCancel.state` - read-only view of in-flight workers, completed ids and so on.

## Development

Before loading the extension, run the pre-flight check:

```
node tools/check-content-script.js
```

It compiles the content script the way a browser does. `node --check` is **not** enough:
the stylesheet lives in a template literal, and a stray backtick inside a CSS comment
closes it early. Node parses the result as a tagged template while the browser refuses
to run the whole file, so the panel appears but nothing works.

It also fails if any shipped file gains a UTF-8 BOM or a non-ASCII character. That is
not pedantry: the status log once went through a UTF-8/cp1252 round trip and every emoji
in it rendered as mojibake, which is why the panel text is deliberately plain ASCII.

`manifest.json` has no `browser_specific_settings` block here: that key is Firefox-only
(Chrome and Edge ignore it). It lives in the Firefox repository's manifest.

### Keeping the two builds in step

There is a parallel Firefox build at
[Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save](https://github.com/Ropaxyz/FireFox-Bulk-Cancel-for-Amazon-Subscribe-Save).
The two `content-script.js` files are meant to stay identical - only the manifests, the
browser-specific bits and the version numbers differ. Fixes to the Amazon page scraping
or the cancel flow usually apply to both.

### Releasing

1. Bump `const VERSION` in `content-script.js` and `version` in `manifest.json` - the
   pre-flight check fails if they disagree.
2. Bump the version badge at the top of this README.
3. Zip `manifest.json`, `background.js`, `content-script.js` and `icons/` and upload that.

## Licence

MIT - see [LICENSE](LICENSE).

Not affiliated with Amazon. Amazon and Subscribe &amp; Save are trademarks of
Amazon.com, Inc. or its affiliates.
