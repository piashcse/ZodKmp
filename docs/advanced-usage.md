# Advanced Usage

## Error Handling

`ZodResult` gives you both a success value and structured failure information:

```kotlin
val userSchema = Zod.objectSchema<User>({
    string("name", Zod.string().min(2))
    string("email", Zod.string().email())
}) { map ->
    User(
        name = map["name"] as String,
        email = map["email"] as String
    )
}

val result = userSchema.safeParse(mapOf("name" to "A", "email" to "invalid-email"))

when (result) {
    is ZodResult.Success -> println("Valid data: ${result.data}")
    is ZodResult.Failure -> result.error.issues.forEach { issue ->
        println("${issue.path.renderPath()}: ${issue.message} [${issue.code}]")
    }
}
```

See [Errors and results](api/errors.md) for issue codes, `flatten()`, result helpers,
throwing variants and localized messages.

## Recursive Schemas

`Zod.lazy` defers building a schema until it is used, which makes self-referencing
schemas possible:

```kotlin
lateinit var category: ZodSchema<Category>
category = Zod.lazy {
    Zod.objectSchema<Category>({
        string("name")
        field("children", Zod.array(category))
    }) { map ->
        Category(
            name = map["name"] as String,
            children = map["children"] as List<Category>
        )
    }
}
```

## Async Validation

Use `refineSuspend` for checks that need `suspend` calls, such as a database or
network lookup, and parse with `safeParseSuspend` / `parseSuspend`:

```kotlin
val uniqueUsername = Zod.string()
    .min(3)
    .refineSuspend({ username ->
        userRepository.isAvailable(username)
    }) { "Username is already taken" }

suspend fun isAvailable(username: String): Boolean =
    uniqueUsername.safeParseSuspend(username) is ZodResult.Success
```

Schemas that contain suspend refinements throw `IllegalStateException` from the
synchronous `parse` / `safeParse`.

## JSON Interop

Convert a `JsonElement` to plain Kotlin values and validate it directly:

```kotlin
import kotlinx.serialization.json.buildJsonObject
import kotlinx.serialization.json.put

val json = buildJsonObject {
    put("name", "Ada")
    put("email", "ada@example.com")
}

val result = userSchema.safeParseJson(json)
```

The suspend variants are `safeParseJsonSuspend` and `parseJsonSuspend`; `parseJson`
returns the validated value or throws.

## JSON Schema Output

Generate a structural JSON Schema (draft 2020-12 style) from any schema:

```kotlin
val jsonSchema = userSchema.toJsonSchema()
```

Object properties, required keys, arrays, unions, literals, enums and supported
constraints are emitted. Transforms, refinements, `catch` and preprocessors are
represented by their input schema; recursive `Zod.lazy` schemas become
`$ref`/`$defs` entries.
