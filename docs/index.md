# ZodKmp: Kotlin Multiplatform Validation

[![Maven Central](https://img.shields.io/maven-central/v/io.github.piashcse/zodkmp.svg)](https://search.maven.org/artifact/io.github.piashcse/zodkmp)
[![Kotlin Version](https://img.shields.io/badge/kotlin-2.4.21-blue.svg?logo=kotlin)](http://kotlinlang.org)
![badge-Android](https://img.shields.io/badge/Platform-Android-brightgreen)
![badge-iOS](https://img.shields.io/badge/Platform-iOS-lightgray)
![badge-desktop](http://img.shields.io/badge/Platform-Desktop-4D76CD.svg?style=flat)
![badge-web](https://img.shields.io/badge/Platform-Web-blueviolet.svg?style=flat)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/piashcse/zodkmp/blob/main/LICENSE)

ZodKmp is a Kotlin Multiplatform implementation of the popular [Zod](https://zod.dev/)
TypeScript validation library. It provides a declarative, type-safe way to validate data in
your Kotlin Multiplatform projects.

## Platform Support

- Android (JVM)
- iOS (Native)
- JVM / desktop
- JS (browser and Node.js)
- Wasm (browser)
- Native (Linux, macOS, Windows)

## Features

- **Declarative schemas** — define validation rules upfront.
- **Compile-time safety** — type-safe outputs built on Kotlin's type system.
- **Immutable architecture** — validations return new schema instances.
- **Kotlin Multiplatform** — works across Android, iOS, JVM, JS, Wasm, and Native.
- **Comprehensive API** — covers all major Zod validation features.
- **Extensible** — add custom validations when you need them.
- **Small dependency footprint** — only `kotlinx-datetime` and `kotlinx-serialization-json`.
- **Clear errors** — detailed, customizable error reporting.

## Installation

### Gradle

Add the dependency to your `build.gradle.kts`:

```kotlin
kotlin {
    sourceSets {
        val commonMain by getting {
            dependencies {
                implementation("io.github.piashcse:zodkmp:2.0.0")
            }
        }
    }
}
```

### Version Catalog

```toml
[versions]
zodkmp = "2.0.0"

[libraries]
zodkmp = { module = "io.github.piashcse:zodkmp", version.ref = "zodkmp" }
```

## Basic Usage

Define a schema and validate data with it:

```kotlin
import com.piashcse.zodkmp.Zod

val userSchema = Zod.objectSchema<User>({
    string("name", Zod.string().min(2))
    string("email", Zod.string().email())
    number("age", Zod.number().min(0.0).max(120.0))
}) { map ->
    User(
        name = map["name"] as String,
        email = map["email"] as String,
        age = map["age"] as Double
    )
}

val userData = mapOf(
    "name" to "John Doe",
    "email" to "john@example.com",
    "age" to 30.0
)

val result = userSchema.safeParse(userData)
when (result) {
    is ZodResult.Success -> println("Valid user: ${result.data}")
    is ZodResult.Failure -> println("Validation errors: ${result.error.errors}")
}
```

## Next Steps

- [Advanced Usage](advanced-usage.md) — error handling and patterns.
- [Code Generation](codegen.md) — generate schemas from annotated data classes.
- [API Reference](api/primitives.md) — explore the full schema API.
