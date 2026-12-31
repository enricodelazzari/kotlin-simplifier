# Coroutines and Flow

## Conventions

- Structured concurrency: launch in a scope with an owner (`viewModelScope`, or an injected scope). No `GlobalScope`, and no `runBlocking` in app code.
- A `suspend` function is safe to call from the main thread. The function that does the blocking work switches with `withContext`, so callers do not have to.
- Inject dispatchers where the project does, so that tests can replace them.
- `suspend` for one result, `Flow` for several over time. A function that returns a `Flow` is normally not `suspend`.
- Expose read-only `StateFlow`, and keep the `MutableStateFlow` private.
- Change state that depends on its previous value with `update { it.copy(...) }`, not `value = value.copy(...)`, which can lose concurrent updates. Keep the block free of side effects, because it can run more than once.
- Prefer `stateIn` over collecting a flow in `init` only to copy it into a `MutableStateFlow`.
- Catch the specific exceptions you can handle. If you must catch `Exception` around a suspending call, rethrow `CancellationException`.

```kotlin
// Avoid
try {
    repository.sync()
} catch (e: Exception) {
    _state.update { it.copy(error = e.message) }
}

// Prefer
try {
    repository.sync()
} catch (e: IOException) {
    _state.update { it.copy(error = e.message) }
}
```

## Behavior traps

- **Sequential calls to `async`** changes ordering, load and failure behavior. It is an optimization to propose, not a simplification.
- **Collecting in `init` to `stateIn`** can change when the upstream starts and stops. `WhileSubscribed` restarts it, `Eagerly` does not. It is only safe when nothing depends on that.
- **`collect` to `collectLatest`**, or `flatMapConcat` to `flatMapLatest`, cancels work in progress.
- **`SharedFlow` or `Channel` to `StateFlow`** drops repeated equal values and replays the last one, so one-off events are lost or repeated.
- **`coroutineScope` and `supervisorScope`** differ in whether one failure cancels the siblings.
- **Removing a `withContext`** that looks redundant can move blocking work to the main thread. Check what the called function does.
- **Narrowing a `catch`** lets through exceptions that used to be handled. Report it instead of changing it during a cleanup.
