---
name: viewinspector
description: ViewInspector tests for SwiftUI views. Use when writing or changing a test that inspects a view, or when a ViewInspector lookup throws.
license: MIT
metadata:
  author: Jon Reid
  version: "1.0"
---

# ViewInspector

STARTER_CHARACTER = 🔍

## Steps

1. **Find the checkout**: `~/Library/Developer/Xcode/DerivedData/<Project>-*/SourcePackages/checkouts/ViewInspector`. Its docs match the project's version. If missing, build the project first.

2. **Confirm API support**: grep `readiness.md` for each view and modifier the test touches. Done when each is accounted for. If one is unsupported, stop and tell user, proposing another way to verify the behavior.

3. **Find a precedent**: look for a similar test in the project, then in the checkout's `Tests/ViewInspectorTests`. For anything still unclear, grep the guide that fits:
   - `guide.md`: `find`, state, environment, custom view modifiers, async
   - `guide_popups.md`: alerts, sheets, confirmation dialogs, popovers
   - `guide_gestures.md`: gestures
   - `guide_styles.md`: button styles and other custom styles

4. **Write the test, then run it.** Done when you have seen it fail for the expected reason, then pass. With TDD, this skill stays active from red through green, while the TDD process decides when to pause and when to write production code.

## Test style

- Inspect with `sut.inspect()` by default. When the test needs the view hosted, make it conform to `TestableView` and use its helpers (https://github.com/jonreid/TestableView):
  - `inspectChangingView` to see the effect of `@State` changing
  - `inspectView(_:environment:value:)` to inject an `@Environment` value, if the project has it

- Find views by accessibility identifier: `.find(viewWithAccessibilityIdentifier: "saveButton").button()`. Find by text only where an identifier can't single out the view, like repeated rows, accessibility actions, and alert or dialog buttons.

- Assign `actualView()` to a variable, then use that:
  ```swift
  let row = try view.find(TaskRow.self).actualView()
  row.onDelete()
  ```
