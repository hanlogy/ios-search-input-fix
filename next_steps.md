# Next Steps

## What We Have in index.html

A minimal working base:

- Idle state: logo + title visible, search input below
- On focus: `search-mode` added to `<html>` via native `focus` event
  - All body children except `#search-view` hidden via `:not(#search-view)`
  - `#search-view header` becomes `position: fixed` at the top
- Tailwind CDN for base styles (matches what a Next.js/Tailwind project would
  produce)
- No results, no blur handler, no ghost scroll fix yet

## Research & Conclusions

**The scroll correction behavior** When the virtual keyboard opens on iOS
Safari/Chrome, the browser scrolls the page (via the native UIScrollView in
WKWebView) to ensure the focused input is visible above the keyboard. This is
the root system behavior.

**The "input pulled out" issue is not a browser bug** This was first observed in
a separate Next.js project. In Next.js, React's `onFocus` is a synthetic event
that goes through React's event delegation system rather than firing directly on
the element. This fires late enough for the browser to calculate the scroll
correction using the old layout (logo + title visible, input below them). The
correction scrolls down, then the class takes effect hiding those elements and
moving the input up — the input ends up off screen. The fix: bind `focus`/`blur`
with native `addEventListener` via `useEffect`. This is an implementation timing
problem, not a system problem.

**Native events work correctly out of the box** In plain HTML with native
`addEventListener('focus')`, the layout is updated before the browser's scroll
calculation runs. No scroll is triggered, no issue.

## What to Do Next

1. **Ghost scroll** — after keyboard opens, the page has phantom scrollable
   space even with no content. The `position: fixed` + `overflow: hidden` lock
   on `html`/`body` in `search-mode` is the fix. Needs to be added to
   `index.html` and verified on device.

2. **Results mode** — add `has-results` class when input has text, show results
   list, release the lock so native document scroll works.

3. **Keyboard dismiss** — blur the input when the user drags ≥ 20px (use
   `touchmove`, not `scroll` event). Verify the re-focus after dismissal works.

4. **Blur / reset to idle** — remove `search-mode` and `has-results` on blur
   when field is empty, reset scroll to top.

5. **Test on real device** — all of the above need verification on iOS Safari
   and Chrome on iPhone.
