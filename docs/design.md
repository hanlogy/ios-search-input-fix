# Search Page UX Requirements

## States

### State 1: Idle (default)

- Logo is at the top, with 56px margin above it
- Title is below the logo
- Search input is below the title
- The page behaves as a normal webpage

### State 2: Search Mode (on input focus)

- Triggered the moment the user taps the search input
- All elements outside the search container (logo, title) are hidden — the page
  itself becomes a search page, not an overlay on top of it
- The search container (search bar + results area) is a direct child of `<body>`
  and owns the full page
- Search bar stays visible at the top of the screen
- Keyboard is open and the search input is ready for input

> **Core design principle:** The page transforms into the search page. There is
> no overlay, no inner scrollable div. The document's own native scroll is
> always used for results. This is intentional — we never introduce a custom
> scroll container.

### State 3: Results Mode (on typing)

- Triggered when the input has at least one character
- Results list appears below the search bar
- The results list is scrollable using the page's natural scroll — no custom
  scroll container
- Scrolling the results dismisses the keyboard (drag ≥ 20px)
- Tapping anywhere in the results list also dismisses the keyboard
- The user can tap the search input again to bring the keyboard back and edit
  the query

### Back to Idle

- Triggered when the input loses focus and the field is empty
- Title reappears
- Page returns to its normal layout
- Scroll position resets to the top

## Element Visibility by State

| Element      | Idle    | Search Mode   | Results Mode            |
| ------------ | ------- | ------------- | ----------------------- |
| Logo         | visible | hidden        | hidden                  |
| Title        | visible | hidden        | hidden                  |
| Search bar   | in flow | top of screen | top of screen           |
| Results list | hidden  | hidden        | visible, scrollable     |
| Keyboard     | closed  | open          | dismisses on scroll/tap |
