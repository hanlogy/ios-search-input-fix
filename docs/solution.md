# Solution

## The Hybrid State-Machine Approach

The solution is a state machine with three states, each managing the document's
scroll and layout differently. The key insight: we only fight the browser during
the narrow window when its scroll correction is harmful. Outside of that window,
the page behaves like a normal webpage.

## State Classes

Two CSS classes are toggled on the `<html>` element to drive all layout changes:

- `search-mode` — the page is in search mode (input focused)
- `has-results` — the input has text and results are visible

## Entering Search Mode

Apply `search-mode` on the native `focus` event:

```js
input.addEventListener('focus', () => {
  document.documentElement.classList.add('search-mode');
});
```

## Solution for Challenge 1: Ghost Scroll on an Empty Page

The `position: fixed` + `overflow: hidden` lock on `html` and `body` eliminates
ghost scroll. A locked document has no phantom scrollable space — the page
cannot be dragged or bounced while the keyboard is open and no results are
showing.

```css
html.search-mode,
html.search-mode body {
  position: fixed;
  overflow: hidden;
  width: 100%;
  height: 100%;
}
```

## Solution for Challenge 2: Native Document Scroll for Results

When the user types and results appear, the lock is released. The document
returns to normal flow so the native scroll handles the results list.

```css
html.has-results,
html.has-results body {
  position: static;
  overflow: auto;
  height: auto;
}
```

There is no custom scrollable container. The results list is a plain `<div>` in
the document, and the document itself scrolls — exactly as a native app would.

## Solution for Challenge 3: Re-focus After Keyboard Dismissal

When the user scrolls to browse results, the keyboard is dismissed by calling
`input.blur()`. Without any workaround, tapping the input again causes an
immediate re-blur — WebKit fires blur right after focus in this scenario.

**Keyboard dismiss is triggered by touch drag, not by scroll events.** A
`touchstart` records the starting Y position, and `touchmove` blurs the input
only if the drag exceeds 20px:

```js
window.addEventListener(
  'touchstart',
  (e) => {
    touchStartY = e.touches[0].clientY;
  },
  { passive: true },
);

window.addEventListener(
  'touchmove',
  (e) => {
    if (document.activeElement === input) {
      if (Math.abs(e.touches[0].clientY - touchStartY) > 20) {
        input.blur();
      }
    }
  },
  { passive: true },
);
```

Using `touchmove` (rather than the `scroll` event) to trigger blur means the
input loses focus during the gesture itself, before the scroll event fires. This
breaks the immediate re-blur cycle and allows the user to tap the input again
cleanly.

## Reset to Idle

When the input blurs and the field is empty, the page resets fully:

```js
input.addEventListener('blur', () => {
  if (input.value.length === 0) {
    document.documentElement.classList.remove('search-mode');
    document.documentElement.classList.remove('has-results');
    window.scrollTo(0, 0);
  }
});
```

---

## Troubleshooting

### Input gets pulled off screen when the keyboard opens (React / Next.js / Vue / Angular)

If you are using a framework, do not use the framework's built-in event binding
(e.g. React's `onFocus`, Vue's `@focus`) to apply `search-mode`. These are
synthetic events that go through the framework's event delegation system rather
than firing directly on the element. This introduces enough delay that by the
time the class is applied, the browser has already calculated the scroll
correction using the old layout — logo and title still visible, input positioned
below them. The correction runs, the class then takes effect hiding those
elements, and the input ends up off screen.

**The fix: bind a native `focus` event listener directly on the element.**

A native listener fires synchronously at the true moment of focus — before the
browser schedules its scroll correction. The layout is already updated when the
calculation runs, the input is already at the top, and no scroll is needed.

In React (via `useEffect`):

```js
useEffect(() => {
  const onFocus = () => document.documentElement.classList.add('search-mode');
  const onBlur = () => document.documentElement.classList.remove('search-mode');
  input.addEventListener('focus', onFocus);
  input.addEventListener('blur', onBlur);
  return () => {
    input.removeEventListener('focus', onFocus);
    input.removeEventListener('blur', onBlur);
  };
}, []);
```

This will cause the issue — do not use:

```jsx
<input
  onFocus={() => document.documentElement.classList.add('search-mode')}
  onBlur={() => document.documentElement.classList.remove('search-mode')}
/>
```
