---
name: viewinspector
description: ViewInspector tests for SwiftUI views. Use when writing or changing a test that inspects a view, or when a ViewInspector lookup throws.
license: MIT
metadata:
  author: Jon Reid
  version: "1.0-beta"
---

# ViewInspector

STARTER_CHARACTER = 🕵️

## Steps

1. **Find the checkout**: run `xcodebuild -showBuildSettings -scheme <Scheme>` in the project folder and take `BUILD_DIR`. The checkout is `../../SourcePackages/checkouts/ViewInspector` from there. Its docs match the project's version. If missing, build the project first.

2. **Confirm API support**: grep `readiness.md` for each view and modifier the test touches. Done when each is accounted for. If one is unsupported, propose a workaround and wait for user's choice.

3. **Find a precedent**: look for a similar test in the project, then in the checkout's `Tests/ViewInspectorTests`. For anything still unclear, grep the guide that fits:
   - `guide.md`: `find`, state, environment, custom view modifiers, async
   - `guide_popups.md`: alerts, sheets, confirmation dialogs, popovers
   - `guide_gestures.md`: gestures
   - `guide_styles.md`: button styles and other custom styles

   Done when every ViewInspector call you plan to use appears in a precedent or guide.

4. **Write the test, then run it.** Done when you have seen it fail for the expected reason, then pass. If the view already behaves correctly, break it temporarily to see the failure, then restore it. With TDD, this skill stays active from red through green, while the TDD process decides when to pause and when to write production code.

## When a lookup throws

Rule out causes in this order. Done when one explains the error and the lookup succeeds.

1. **Outdated ViewInspector**: if existing tests with simple lookups also throw, the project's version may predate the OS under test, whose SwiftUI internals it can't read. Propose updating it.
2. **Unsupported API**: do steps 1–2 above.
3. **View not in the inspected hierarchy**: check that the identifier is right, its condition is true, and the view is hosted if the test changes `@State` or injects an `@Environment` value.

## Test style

- Write ViewInspector tests in XCTest, even when the project's other tests use Swift Testing. A test that changes `@State` or injects an `@Environment` value needs the view **hosted**: its inspection closure runs only once the view appears, so the test must wait on an `XCTestExpectation`. TestableView's helpers do that waiting.

  Rare exception: a test that only checks initial state can assert directly on `sut.inspect()`, with nothing to wait for, so it can use Swift Testing.

- Test behavior: what the view does, what it communicates (like a button's destructive role), and any conditional, even one that affects appearance. By default, leave purely cosmetic styling to SwiftUI previews.

- Inspect with `sut.inspect()` by default. When the test needs the view hosted, follow the project's existing approach. If it has none, ask the user to choose between [TestableView](https://github.com/jonreid/TestableView) and the approaches in `guide.md` under "Views using `@State`, `@Environment` or `@EnvironmentObject`".

- In projects using TestableView, make a view that needs hosting conform to it, and use its helpers:
  - `inspectChangingView` to see the effect of `@State` changing
  - `inspectView(_:environment:value:)` to inject an `@Environment` value, if the project has it

- Find views by accessibility identifier, adding one to the production view if needed, or by type for child views and containers like sheets. Use `find` rather than walking the hierarchy (`vStack().button(0)`), so tests survive layout changes. Find by text only where an identifier can't single out the view, like repeated rows, accessibility actions, and alert or dialog buttons.

- Wrap each `find` in a helper named in domain terms, in an extension of `InspectableView`:
  ```swift
  private extension InspectableView {
      func saveButton() throws -> InspectableView<ViewType.Button> {
          try find(viewWithAccessibilityIdentifier: "saveButton").button()
      }
  }
  ```
  Then a test reads `try sut.inspect().saveButton().tap()`. When every test wants the same value from a view, return that value instead, like a `String` from `.text().string()`.

- Assign `actualView()` to a variable before using its properties or calling its closures, rather than chaining. This separates finding the view from acting on it, which reads better.

- Pair every absence test with a **positive control**: first find a sibling in the same container, then assert that only the final `find` throws. A broken identifier then fails the test instead of passing as "absent". To see it fail, make the view always show the element.
