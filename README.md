# ViewInspector Skill

A coding agent skill to write unit tests of SwiftUI views using Alexey Naumov’s [ViewInspector](https://github.com/nalexn/ViewInspector).

SwiftUI resists unit testing, because views don’t expose their internal structure. [ViewInspector overcomes this](https://qualitycoding.org/viewinspector-swiftui-testing/) by providing an inspectable copy of your views. Tests can find subviews, read their text and other attributes, and tap buttons to trigger their actions.

But ViewInspector doesn’t support all views and modifiers, and the API is quite extensive. Agents may suggest non-existent methods, or try to examine items which don’t have ViewInspector support.

So this skill has your agent look things up, using the version of ViewInspector you have in your project.

## What It Does

The skill helps your agent to:

1. **Find the checkout.** Through Swift Package Manager, your project already has a copy of ViewInspector (including its documentation and tests). The agent locates these using `xcodebuild`.
2. **Check API support.** For each view and modifier, the agent checks if they are supported by ViewInspector. Where they are not, the agent proposes a workaround and waits for your decision.
3. **Look for examples.** The best place to search for examples you can lean on is your own code. Another great place is ViewInspector’s own unit tests. And of course, the agent can check ViewInspector’s documentation.
4. **Create and execute tests.** Your agent creates tests and runs them. To confirm that a test works correctly, we must see the test both fail and pass. If a test already functions correctly, your agent temporarily disables the functionality to cause the test to fail. Throughout this process, the skill remains active to assist you.

If a search for a subview fails, the agent first checks that you’re using an up-to-date version of ViewInspector. Then it verifies that the subview is actually part of the view hierarchy. Finally, it checks whether ViewInspector supports that element.

### Style

For tests which check changing values or an injected environment variable, ViewInspector triggers the change and waits for an XCTestExpectation to know when the view has updated. Consequently, tests almost always require XCTest. (There is one exception: tests that simply check a view’s initial state can examine it immediately and so may use Swift Testing.)

This skill also promotes a certain style of testing views:

- [Test behavior](https://qualitycoding.org/what-to-test-in-swiftui/): if the UI does something meaningful, I want to write a test for it. Don’t test appearance: visual design is a human judgement.
- The agent will follow your project’s existing approach. If there isn’t one, you can choose between [TestableView](https://github.com/jonreid/TestableView) (which hides boilerplate) or approaches from ViewInspector’s documentation.
- [Find views by accessibility identifier](https://qualitycoding.org/find-swiftui-views-unit-tests/) to avoid locking down a particular layout. Use custom helpers to `find` views so that tests express domain terms.
- When using `actualView()` to access a custom view, assign it to a named variable instead of chaining to improve readability.
- For each test of non-existence, also write a positive test.

## Example

Here’s the type of test this skill aims to help you create. (This is from the TestableView sample app.)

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

- An Xcode project that imports ViewInspector through Swift Package Manager, connected to your test target. The skill finds your copy of ViewInspector.
- (Optional) [Add TestableView to your project](https://github.com/jonreid/TestableView#adding-it-to-your-project) to reduce ViewInspector boilerplate for views that change state.

To create a new app that already comes loaded with ViewInspector and TestableView, use my [Agentic SwiftUI Starter](https://github.com/jonreid/AgenticSwiftUIStarter).

## Installation

Easiest: use the [skills CLI](https://github.com/vercel-labs/skills), which works with Claude Code, Codex, Cursor, and many other agents:

```
npx skills add jonreid/ViewInspectorSkill
```

This installs into your current project. Add `-g` to make it available across all projects.

Alternatively, you can clone this repo and symlink the skill into your agent’s skills folder. For example, for Claude Code:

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

- [TestableView](https://github.com/jonreid/TestableView): Simplify ViewInspector tests that use `@State` or `@Environment`, so you can concentrate on what you are testing.
- [Agentic SwiftUI Starter](https://github.com/jonreid/AgenticSwiftUIStarter): Begin developing an app using a starter project optimized for agentic development. Uses a simple architecture to optimize test feedback speed. Provides code smell analysis with coaching on every commit.
- [TDD Skill](https://github.com/jonreid/TDDSkill): Keep your agent from jumping straight to code and backfilling potentially meaningless tests. Create a test plan. Go through red/green/refactor in small steps. Predict each failure and success, stopping when something unexpected occurs.
- [Discovery Tree Skill](https://github.com/jonreid/DiscoveryTreeSkill): Instead of a flat to-do list, see your work as a tree. Break tasks into subtasks (and sub-subtasks) only as you discover what they need, and see at a glance what’s done, in progress, or blocked.

## About the Author

Jon Reid is the author of _[iOS Unit Testing by Example](https://iosunittestingbyexample.com)._  
Find more at [Quality Coding](https://qualitycoding.org).

[![Bluesky](https://img.shields.io/bluesky/followers/qualitycoding.org)](https://bsky.app/profile/qualitycoding.org)
[![Mastodon](https://img.shields.io/mastodon/follow/109765011064804734?domain=https%3A%2F%2Fiosdev.space)](https://iosdev.space/@qcoding)
[![GitHub](https://img.shields.io/github/stars/jonreid)](https://github.com/jonreid)

