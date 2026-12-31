# Kotlin Multiplatform and desktop

## Conventions

- Put code in the most common source set where it compiles, and keep platform source sets thin.
- `commonMain` cannot use `java.*`, `android.*` or JVM-only libraries. Look for a multiplatform library the project already has before writing platform code.
- Prefer an interface in common code with an implementation supplied by each platform, usually through DI. Use `expect`/`actual` for small functions and values. An `expect class` is rarely needed.
- When the same `actual` appears on several targets, move it to a shared intermediate source set.
- Check the intermediate source sets the project defines before creating one.

## Desktop

- `Dispatchers.Main` on desktop needs `kotlinx-coroutines-swing` at runtime.
- Do not block the UI thread with file or network access. Use `withContext(Dispatchers.IO)` in JVM code.
- Build paths with `Path` or `File`, never by joining strings with `/` or `\`. Store app data in the location each operating system expects, not in the working directory.
- Do not assume touch or one fixed size: windows resize, and users expect keyboard shortcuts, focus and hover to work.

## Behavior traps

- **Public declarations in a framework exported to iOS are Swift API.** Renaming them, changing default arguments or turning a class into a `data class` can break Swift code that Gradle does not compile here.
- **Compiling for the JVM proves nothing about iOS.** Apple targets need a Mac to be fully built and tested. If you could not check them, say so.
- **Exceptions reaching Swift** from a function without `@Throws` terminate the app. Do not remove the annotation as unused.
- **Moving code from a platform source set to `commonMain`** can swap the implementation behind the same name, for example a different regex engine or number formatting.
