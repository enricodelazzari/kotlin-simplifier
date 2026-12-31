# Kotlin Simplifier

Plugin per [Claude Code](https://code.claude.com/docs/en/plugins) che migliora il codice Kotlin scritto con l'AI, per app mobile e desktop (Android, Compose, Compose Desktop, Kotlin Multiplatform).

È ispirato all'approccio di Laravel, che agisce in due momenti:

| Momento | Laravel | Qui |
| --- | --- | --- |
| Mentre l'AI scrive | linee guida di [Boost](https://github.com/laravel/boost) | skill `kotlin-guidelines` |
| Dopo che ha scritto | agente [`laravel-simplifier`](https://github.com/laravel/agent-skills) | agente `kotlin-simplifier` |

## Installazione

```
/plugin marketplace add enricodelazzari/kotlin-simplifier
/plugin install kotlin@kotlin-simplifier
```

## Uso

La skill si attiva quando Claude lavora su file `.kt`. Per ripulire il codice appena scritto:

```
> Usa l'agente kotlin-simplifier sulle modifiche recenti
```

oppure, su file precisi:

```
> Usa l'agente kotlin-simplifier su ProfileViewModel.kt
```

L'agente:

- lavora solo sul codice modificato di recente, se non gli indichi altro
- non cambia il comportamento: i bug che trova li segnala, non li corregge
- compila ed esegue i test prima e dopo
- non fa commit

## Adattarlo al progetto

Le convenzioni del progetto hanno la precedenza su quelle del plugin. Scrivile nel `CLAUDE.md` della tua app, per esempio:

```markdown
- DI con Koin, niente Hilt
- Ogni schermata ha `XxxScreen`, `XxxContent` e `XxxViewModel`
- Test: `./gradlew :shared:jvmTest`
```

## Struttura

```
kotlin/
├── agents/kotlin-simplifier.md        # come semplificare
└── skills/kotlin-guidelines/
    ├── SKILL.md                       # regole generali e modifiche insidiose
    └── references/                    # Compose, coroutine, multiplatform
```

## Sviluppo

```sh
claude plugin validate . && claude plugin validate ./kotlin
claude --plugin-dir ./kotlin
```

## Licenza

[MIT](LICENSE)
