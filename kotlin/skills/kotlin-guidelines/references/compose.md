# Compose

Applies to Jetpack Compose and Compose Multiplatform.

## Structure

- Separate the screen that obtains state from the content that draws it: `ProfileScreen(viewModel)` collects, `ProfileContent(state, onSave)` is stateless and can be previewed.
- Hoist state to the lowest common owner. Pass values down and events up as lambdas. Do not pass a `ViewModel` or a `MutableState` into child composables.
- Pass a composable the values it needs, not a large object it reads one field from.
- A reusable component takes `modifier: Modifier = Modifier` as its first optional parameter and applies it once, to its root element.
- Extract a composable when a piece has its own name and responsibility, not to reach a line count.
- Use theme colors, typography and string resources where the project does. Avoid hard-coded values.

## State

- Do not store what you can compute. If the inputs are parameters or state, calculate it directly. Use `remember(inputs)` when it is expensive, and `derivedStateOf` only when the inputs change much more often than the result (such as a scroll position).
- Do not use `LaunchedEffect` to copy one state into another. Derive it.
- One immutable UI state per screen. Use a sealed type when loading, content and error exclude each other, instead of several booleans.
- `rememberSaveable` for user input that must survive recreation of the activity.
- With Kotlin 2.0.20 or later, strong skipping is on by default, so `remember` around a lambda for performance alone is normally unnecessary.
- Give lazy list items a stable `key` when they can move or be removed.

```kotlin
// Avoid
var isValid by remember { mutableStateOf(false) }
LaunchedEffect(email) { isValid = email.contains("@") }

// Prefer
val isValid = email.contains("@")
```

## Behavior traps

- **Modifier order matters.** `padding().background()` and `background().padding()` draw differently, and `clickable` before or after `padding` changes the touch area.
- **Keys of `remember` and `LaunchedEffect`** decide when they restart. Adding or removing one changes behavior, even if it looks like a missing or unused dependency.
- **`remember` to `rememberSaveable`**, or back, changes what survives recreation.
- **Moving a composable** to another place in the tree, for example into an `if` branch, can reset its remembered state.
- **`collectAsState()` to `collectAsStateWithLifecycle()`** stops collection in the background. It is usually the right choice on Android, but it is a change to propose, not a cleanup.
- **Extracting a composable out of a `Row`, `Column` or `Box`** loses the scope that `weight` and `align` need. Pass the modifier in from the caller.
