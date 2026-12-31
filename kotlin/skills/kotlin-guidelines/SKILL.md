---
name: kotlin-guidelines
description: Conventions for writing, refactoring and reviewing Kotlin in Android, Compose, Compose Desktop and Kotlin Multiplatform apps. Use whenever you create or modify .kt files.
---

# Kotlin guidelines

Conventions already present in the project win over this document.

## Before writing

- Read the versions the project uses (`gradle/libs.versions.toml`, build files) and use only APIs available in them. If unsure whether an API exists or is stable in that version, check the documentation or the dependency's sources rather than relying on memory.
- Search the project for an existing helper, component or type before creating one.
- Do not add dependencies or modules, and do not change versions, without approval.

Load the reference that matches the code you are touching:

- UI with `@Composable` functions: [references/compose.md](references/compose.md)
- `suspend`, `Flow`, `ViewModel`, scopes: [references/coroutines.md](references/coroutines.md)
- `commonMain`, `expect`/`actual`, iOS or desktop targets: [references/multiplatform.md](references/multiplatform.md)

## Language

- `val` over `var`, and read-only collection types in signatures.
- Model closed sets of states with a `sealed interface` or `enum`, and handle them with an exhaustive `when` **without `else`**, so that a new case fails to compile instead of falling through.
- Handle null where it enters, with an early return or `?:`. Avoid `!!`. Where null means a programming error, use `requireNotNull` or `checkNotNull` with a message.
- Guard clauses over nested `if`. `when` over `if`/`else if` chains with three or more branches.
- Declare return types on public functions, and on any function whose type is not obvious from its body.
- Expression bodies are for a single simple expression, not for squeezing in a long chain.
- Use named arguments for booleans and for neighbouring arguments of the same type.
- Default arguments over overloads. Top-level functions over `Utils` objects.
- Use the standard library: `associateBy`, `groupBy`, `partition`, `buildList`, `sumOf`, `firstOrNull`.

## Scope functions

Use one when it removes a temporary variable or groups the configuration of an object. Do not nest them, and do not chain several in one expression. A plain `if (x != null)` is often clearer than `x?.let { }`, and is the right choice when there is an `else`.

```kotlin
// Avoid
user?.let { u -> u.address?.let { a -> show(a.city) } ?: showEmpty() } ?: showEmpty()

// Prefer
val address = user?.address
if (address == null) {
    showEmpty()
} else {
    show(address.city)
}
```

## Restraint

AI-written Kotlin tends to have too much of everything. Leave out:

- an interface with one implementation and no fake, platform variant or module boundary that needs it
- a use case, mapper or wrapper that only forwards a call, unless the project does this consistently
- `try`/`catch` that only logs, or that catches `Exception` "to be safe"
- parameters, configuration and generics for needs nobody has yet
- comments and KDoc that restate the name of what they describe. Keep comments that explain *why*

## Behavior traps

These edits look like pure cleanup and are not. When refactoring, make them only after checking that the difference cannot matter here.

| Edit | What changes |
| --- | --- |
| `if (x != null) a() else b()` to `x?.let { a() } ?: b()` | `b()` also runs when `a()` returns null |
| `!!` to `?: return` | a crash becomes a silent no-op |
| `try`/`catch` to `runCatching` | also catches `Error` and, in `suspend` code, `CancellationException` |
| throwing explicitly to `require`/`check` | `require` throws `IllegalArgumentException`, `check` and `error` throw `IllegalStateException` |
| `class` to `data class`, or back | equality changes, and with it `StateFlow` emissions, `distinct`, map keys and recomposition |
| `List` operations to `asSequence()` | laziness changes the order and number of side effects |
| `val x = f()` to `get() = f()` or `by lazy` | when and how often `f()` runs |
| mutable list to `toList()`, or dropping the copy | whether callers see later changes |
| Renaming a property | breaks JSON, database columns, preferences, saved state and navigation arguments when the name is the key |
| Renaming a parameter | breaks callers using named arguments |
| Removing "unused" code | it may be used through reflection, DI, the manifest, `@Preview`, or from Swift |
