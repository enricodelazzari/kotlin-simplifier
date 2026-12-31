# Kotlin Simplifier

A [Claude Code](https://code.claude.com/docs/en/plugins) plugin that improves AI-written Kotlin for mobile and desktop apps (Android, Compose, Compose Desktop, Kotlin Multiplatform).

It is inspired by Laravel's approach, which works at two moments:

| Moment | Laravel | Here |
| --- | --- | --- |
| While the AI writes | [Boost](https://github.com/laravel/boost) guidelines | `kotlin-guidelines` skill |
| After it has written | [`laravel-simplifier`](https://github.com/laravel/agent-skills) agent | `kotlin-simplifier` agent |

## Installation

```
/plugin marketplace add enricodelazzari/kotlin-simplifier
/plugin install kotlin@kotlin-simplifier
```

## Usage

The skill activates when Claude works on `.kt` files. To clean up code that was just written:

```
> Use the kotlin-simplifier agent on the recent changes
```

or, for specific files:

```
> Use the kotlin-simplifier agent on ProfileViewModel.kt
```

The agent:

- works only on recently modified code, unless you tell it otherwise
- does not change behavior: it reports the bugs it finds instead of fixing them
- compiles and runs the tests before and after
- does not commit

## Adapting it to your project

Your project's conventions take precedence over the plugin's. Write them in your app's `CLAUDE.md`, for example:

```markdown
- DI with Koin, no Hilt
- Every screen has an `XxxScreen`, an `XxxContent` and an `XxxViewModel`
- Tests: `./gradlew :shared:jvmTest`
```

## Structure

```
kotlin/
├── agents/kotlin-simplifier.md        # how to simplify
└── skills/kotlin-guidelines/
    ├── SKILL.md                       # general rules and behavior traps
    └── references/                    # Compose, coroutines, multiplatform
```

## Development

```sh
claude plugin validate . && claude plugin validate ./kotlin
claude --plugin-dir ./kotlin
```

## License

[MIT](LICENSE)
