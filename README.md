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

## Example

An actual run of the agent on a small test project. Before:

```kotlin
suspend fun load(id: String) {
    try {
        val user = api.load(id)
        if (user != null) {
            if (user.address != null) {
                if (user.address.city != null) {
                    _state.value = _state.value.copy(status = Status.READY, label = user.name + " - " + user.address.city)
                } else {
                    _state.value = _state.value.copy(status = Status.READY, label = user.name + "")
                }
            } else {
                _state.value = _state.value.copy(status = Status.READY, label = user.name + "")
            }
        } else {
            _state.value = _state.value.copy(status = Status.FAILED, error = "not found")
        }
    } catch (e: Exception) {
        _state.value = _state.value.copy(status = Status.FAILED, error = e.message)
    }
}
```

After:

```kotlin
suspend fun load(id: String) {
    try {
        val user = api.load(id)
        if (user == null) {
            _state.value = _state.value.copy(status = Status.FAILED, error = "not found")
            return
        }
        val city = user.address?.city
        val label = if (city != null) "${user.name} - $city" else "${user.name}"
        _state.value = _state.value.copy(status = Status.READY, label = label)
    } catch (e: Exception) {
        _state.value = _state.value.copy(status = Status.FAILED, error = e.message)
    }
}
```

It left these problems in place and reported them, because fixing them would change behavior:

- `catch (e: Exception)` also catches `CancellationException`, so a cancelled load ends up as `FAILED`
- when `user.name` is null, the label is the text `"null"`
- `error` is not cleared when a load succeeds after a failed one
- `_state.value = _state.value.copy(...)` can lose concurrent updates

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
