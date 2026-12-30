# Collapsible Text View

A SwiftUI text view with View More and View Less. The button appears only when the text is longer than the limit you set.

```swift
CollapsableTextView("A long paragraph…", lineLimit: 3)
```

## How it works

SwiftUI's `Text` doesn't report whether it was truncated. This view lays out the full text in a hidden, zero-height scroll view, measures it with `GeometryReader`, and compares that height with the line limit.

## Good to know

The comparison assumes 22 points per line at the `.body` font. If you change the font or support larger Dynamic Type sizes, update that value.

To use it, copy `CollapsableTextView` from `ContentView.swift` into your project.
