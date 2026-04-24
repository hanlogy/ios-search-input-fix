# Technical Challenges

## The Core Problem: WebKit's Scroll-to-Reveal Behavior

When an `<input>` is focused on iOS Safari/Chrome, the virtual keyboard opens
and the browser scrolls the page to ensure the focused input is visible above
the keyboard. This scroll is performed by the native `UIScrollView` that wraps
the entire web content in WKWebView — it is this native container that shifts,
not the document's own scroll model.

## Challenge 1: Ghost Scroll on an Empty Page

After the native scroll correction occurs, the page appears to have scrollable
space even though there is no real content. The user can drag the page around
and it feels wobbly. This phantom scrollability persists as long as the keyboard
is open.

## Challenge 2: Native Document Scroll Must Be Preserved

The results list must use the document's native scroll — no custom scrollable
container (e.g. a `position: fixed` overlay with `overflow: auto` inside).
Custom scroll containers feel unnatural on iOS and lose native momentum
scrolling behavior.

## Challenge 3: Re-focus After Keyboard Dismissal

When the user dismisses the keyboard by scrolling and then taps the search input
again to edit their query, the input immediately blurs. This is a WebKit quirk
that requires a specific workaround to allow the user to re-focus the input in
results mode.
