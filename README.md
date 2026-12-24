# ViewInspector Skill

This is a coding agent skill for writing unit tests of SwiftUI views using [ViewInspector](https://github.com/nalexn/ViewInspector) by Alexey Naumov.

SwiftUI resists unit testing, because views don’t expose their internal structure. [ViewInspector gets past that](https://qualitycoding.org/viewinspector-swiftui-testing/). It gives your test an inspectable copy of a view, so you can find subviews, read their text and other attributes, and tap buttons to trigger their actions.

But ViewInspector’s API is large, and its support for SwiftUI varies by view and modifier. An agent might guess at calls that don’t exist, or keep trying to inspect something ViewInspector doesn’t support.

This skill has your agent look things up instead, in the version of ViewInspector your project uses.

## What It Does

The skill walks your agent through these steps:

1. **Find the checkout.** Xcode has already downloaded ViewInspector’s source, including its guides and tests. They match your project’s version. The agent asks `xcodebuild` where they are.
2. **Confirm API support.** Check ViewInspector’s readiness list for each view and modifier the test touches. If one is unsupported, the agent proposes a workaround and waits for your choice.
3. **Find a precedent.** Look for a similar test in your project, then in ViewInspector’s own tests, then in its guides.
4. **Write the test, then run it.** The agent has to see the test fail for the expected reason, then pass. If the view already works, the agent breaks it temporarily to see the failure. With TDD, the skill stays active from red through green, while your TDD process sets the pace.

When a ViewInspector lookup throws, the agent rules out an outdated ViewInspector, then an unsupported API, then checks that the view is in the inspected hierarchy.

It also guides the style of the tests:

- Write them in XCTest, even if your other tests use Swift Testing. To test changing state or an injected environment value, ViewInspector has to host the view and inspect it once it appears, so the test waits on an `XCTestExpectation`. The rare exception is a test that only checks initial state: it can inspect the view right away, so it can use Swift Testing.
- Test behavior, including any conditional. Leave purely cosmetic styling to SwiftUI previews.
- Call `inspect()` directly unless the test needs the view hosted. Then follow your project’s existing approach. If there isn’t one, the agent asks you to choose between [TestableView](https://github.com/jonreid/TestableView), which hides the boilerplate, and ViewInspector’s own approaches.
- Find views by accessibility identifier, or by type for child views and containers. Find by text only where an identifier can’t single out the view.
- Wrap each `find` in a helper named in domain terms.
- Assign `actualView()` to a variable before using it.
- Pair every absence test with a positive control, so a broken identifier can’t pass as “absent”.

## Example

Here’s the style of test it aims for, adapted from the TestableView sample app:

```swift
@MainActor
func test_incrementOnce_withTestableView() throws {
    var sut = ContentView()

    inspectChangingView(&sut) { view in
        try view.incrementButton().tap()

        XCTAssertEqual(try view.count(), "1")
    }
}

private extension InspectableView {
    func incrementButton() throws -> InspectableView<ViewType.Button> {
        try find(viewWithAccessibilityIdentifier: "increment").button()
    }

    func count() throws -> String {
        try find(viewWithAccessibilityIdentifier: "count").text().string()
    }
}
```

## Requirements

- An Xcode project that gets ViewInspector through Swift Package Manager, linked to your test target. The skill finds its source through your scheme’s build settings.
- Optional: for tests that need the view hosted, [add TestableView to your project](https://github.com/jonreid/TestableView#adding-it-to-your-project).

To start a new app with ViewInspector and TestableView already set up, use the [Agentic SwiftUI Starter](https://github.com/jonreid/AgenticSwiftUIStarter).

## Installation

Using the [skills CLI](https://github.com/vercel-labs/skills), which works with Claude Code, Codex, Cursor, and other agents:

```
npx skills add jonreid/ViewInspectorSkill
```

This installs into your current project. Add `-g` to make it available across all projects.

Or clone this repo and symlink the skill into your agent’s skills folder. For Claude Code:

```
git clone https://github.com/jonreid/ViewInspectorSkill.git
ln -s "$PWD/ViewInspectorSkill/skills/viewinspector" ~/.claude/skills/viewinspector
```

Update with `git pull`.

## Learn More Here

- [SwiftUI Testing: Unit Tests vs UI Tests](https://qualitycoding.org/beyond-ui-tests-why-swiftui-unit-testing-matters/)
- [What to Test (and What Not to Test) in SwiftUI](https://qualitycoding.org/what-to-test-in-swiftui/)
- [Getting Started with ViewInspector for SwiftUI Testing](https://qualitycoding.org/viewinspector-swiftui-testing/)
- [ViewInspector for SwiftUI: Weighing the Risks and Benefits](https://qualitycoding.org/viewinspector-risks-benefits/)
- [Find SwiftUI Views in Unit Tests, the Robust Way](https://qualitycoding.org/find-swiftui-views-unit-tests/)
- [TDD with SwiftUI](https://qualitycoding.org/tdd-swiftui-series/), the full series

## STARTER_CHARACTER

This skill defines `STARTER_CHARACTER = 🕵️` at the top. On every reply, it shows that your AI tool is still following the skill’s instructions.

To activate this, add the following to your global AGENTS.md or CLAUDE.md:
```
Always start replies with STARTER_CHARACTER + space (default: 🍀). Stack other markers after it, never replace it:
- Running skill's STARTER_CHARACTER: from invocation through the reply reporting its task done
```

Pick any default emoji you like — it confirms your tool is reading your ground rules. When a skill activates, its emoji appears after the default starter character until it’s done using that skill.

Without this line in your global AGENTS.md or CLAUDE.md, you lose that ongoing sign that your agent is still following the skill.

## See Also

- [TestableView](https://github.com/jonreid/TestableView): Cut the boilerplate from ViewInspector tests of views that use `@State` or `@Environment`, so you can zero in on your test’s intent.
- [Agentic SwiftUI Starter](https://github.com/jonreid/AgenticSwiftUIStarter): Start your app from a template built for agentic coding with rapid test feedback. It comes with ViewInspector and TestableView, a fast-testing Core package, and code smell coaching on each commit.
- [TDD Skill](https://github.com/jonreid/TDDSkill): Keep your agent from jumping straight to code. It plans the test order, predicts each failure, and moves through red, green, and refactor in small steps, stopping when something surprises it.
- [Discovery Tree Skill](https://github.com/jonreid/DiscoveryTreeSkill): Instead of a flat to-do list, see your work as a tree. Break tasks into subtrees only as you discover what they need, and see at a glance what’s done, in progress, or blocked.

## About the Author

Jon Reid is the author of _[iOS Unit Testing by Example](https://iosunittestingbyexample.com)._  
Find more at [Quality Coding](https://qualitycoding.org).

[![Bluesky](https://img.shields.io/bluesky/followers/qualitycoding.org)](https://bsky.app/profile/qualitycoding.org)
[![Mastodon](https://img.shields.io/mastodon/follow/109765011064804734?domain=https%3A%2F%2Fiosdev.space)](https://iosdev.space/@qcoding)
[![GitHub](https://img.shields.io/github/stars/jonreid)](https://github.com/jonreid)

