# Sources

## iOS Safari Keyboard & Viewport Behavior

- [The Eccentric Ways of iOS Safari with the Keyboard](https://blog.opendigerati.com/the-eccentric-ways-of-ios-safari-with-the-keyboard-b5aa3f34228d)
  — explains how Safari moves the browser window upward when the keyboard opens
- [Mobile Safari, position: fixed and the virtual keyboard](https://medium.com/@im_rahul/safari-and-position-fixed-978122be5f29)
  — confirms that `position: fixed` is not honored by Safari when the keyboard
  is open
- [Preventing iOS Safari scrolling when focusing on input elements](https://gist.github.com/kiding/72721a0553fa93198ae2bb6eefaa3299)
  — practical workarounds for the input focus scroll behavior

## Android Chrome vs iOS Safari

- [Chrome on Android viewport resize behavior changes (Chrome 108)](https://developer.chrome.com/blog/viewport-resize-behavior)
  — documents how Android Chrome changed its keyboard/viewport behavior in
  Chrome 108, and how it compares to iOS Safari
- [VirtualKeyboard API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/VirtualKeyboard_API)
  — the emerging web standard API for controlling keyboard behavior; iOS Safari
  does not support it

## WKWebView / Native Layer

- [Nasty Scroll Bug in WKWebView in iOS 12](https://fek.io/blog/nasty-scroll-bug-in-the-wk-web-view-in-i-os-12/)
  — native-layer scroll issues in WKWebView
- [Keyboard Dismissal Leaves Viewport Shifted in iOS 12](https://github.com/apache/cordova-ios/issues/417)
  — confirms the viewport shift is happening at the native UIScrollView level
