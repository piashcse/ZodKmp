# Primitives

## String

Validate string values with various constraints:

```kotlin
val stringSchema = Zod.string()

// Length constraints and transforms
val constrainedString = Zod.string()
    .min(5, "String must be at least 5 characters")
    .max(100, "String must be at most 100 characters")
    .trim()
    .toLowerCase()

// Content checks
val greeting = Zod.string()
    .startsWith("Hello")
    .endsWith("World")
    .includes("test")
    .regex(Regex("^[A-Za-z ]+$"), "Must contain only letters and spaces")

// Format checks
val emailSchema = Zod.string().email()
val urlSchema = Zod.string().url()

// Checks run in declaration order. Lengths count Unicode code points.
val exactlyTen = Zod.string().length(10)
```

String transforms (`trim()`, `toLowerCase()`, `toUpperCase()`) also run in declaration
order, so `Zod.string().min(4).trim()` checks the raw value while
`Zod.string().trim().min(4)` checks the trimmed value.

### String Formats

Validate common string formats:

```kotlin
val uuidSchema = Zod.string().uuid()
val ipv4Schema = Zod.string().ipv4()
val ipv6Schema = Zod.string().ipv6()
val ipSchema = Zod.string().ip()          // accepts IPv4 or IPv6
val emojiSchema = Zod.string().emoji()
val cuidSchema = Zod.string().cuid()
val cuid2Schema = Zod.string().cuid2()      // exactly 24 characters by default
val ulidSchema = Zod.string().ulid()
val nanoidSchema = Zod.string().nanoid()    // exactly 21 characters by default
val datetimeSchema = Zod.string().datetime()   // ISO-8601
val base64Schema = Zod.string().base64()
val base64urlSchema = Zod.string().base64url()

// Usage
val valid = uuidSchema.safeParse("123e4567-e89b-12d3-a456-426614174000") // Success
val invalid = uuidSchema.safeParse("not-a-uuid")                          // Failure
```

## Number

Validate numeric values:

```kotlin
val numberSchema = Zod.number()

// `.min` / `.max` are aliases for `.gte` / `.lte`
val constrainedNumber = Zod.number()
    .gte(5.0, "Must be greater than or equal to 5")
    .lte(50.0, "Must be less than or equal to 50")
    .int("Must be an integer")
    .multipleOf(0.5, "Must be a multiple of 0.5")

// Exclusive bounds and helpers
val score = Zod.number().gt(0.0).lt(100.0)
val positive = Zod.number().positive()
val negative = Zod.number().negative()
val nonPositive = Zod.number().nonPositive()
val nonNegative = Zod.number().nonNegative()
val percentage = Zod.number().range(0.0, 100.0)
val finite = Zod.number().finite()

// Numeric strings require opt-in coercion:
Zod.number().safeParse("42")     // Failure
Zod.coerce.number().parse("42")  // 42.0
```

## Long

Validate 64-bit integers (the Kotlin analog of Zod's `bigint`):

```kotlin
val longSchema = Zod.long()
val positiveId = Zod.long().positive().max(1_000_000)

// Usage (accepts Long and integral numbers; strings require Zod.coerce.long())
val result1 = longSchema.safeParse(9223372036854775807L) // Success
val result2 = longSchema.safeParse(42)                    // Success
val result3 = Zod.coerce.long().safeParse("7")            // Success
val result4 = longSchema.safeParse(3.14)                  // Failure
```

## Boolean

Validate boolean values:

```kotlin
val booleanSchema = Zod.boolean()

// Require a specific value
val enabled = Zod.boolean().isEqual(true)

// Strings require opt-in coercion:
Zod.boolean().safeParse("true")     // Failure
Zod.coerce.boolean().parse("true")  // true
```

## Date

Validate `kotlinx.datetime.LocalDateTime` values. `LocalDate` is also accepted and
normalized to midnight:

```kotlin
val dateSchema = Zod.date()

// With constraints
val constrainedDate = Zod.date()
    .min(LocalDateTime(2020, 1, 1, 0, 0), "Date must be after 2020")
    .max(LocalDateTime(2030, 12, 31, 23, 59), "Date must be before 2030")

// ISO-8601 strings require opt-in coercion:
Zod.coerce.date().parse("2023-01-01T12:00:00Z")
```

## Null & Undefined

Validate null and undefined values. Kotlin represents both as `null` (or a missing
object property):

```kotlin
val nullSchema = Zod.nullType()
val undefinedSchema = Zod.undefined()

// `Zod.null()` is an alias for Zod.nullType()
val nullAlias = Zod.`null`()
```

## Literals

Validate exact literal values:

```kotlin
val literalSchema = Zod.literal("admin")
val numberLiteral = Zod.literal(42)
val booleanLiteral = Zod.literal(true)
```

Literal accepts multiple values and returns a union of literals. A single value
returns a plain `ZodLiteral`, and no values returns `ZodNever`:

```kotlin
val statusLiteral = Zod.literal("draft", "published", "archived")
val result1 = statusLiteral.safeParse("published") // Success
val result2 = statusLiteral.safeParse("deleted")   // Failure
```

## Any

Accepts any value without validation. `Zod.unknown()` behaves the same way in this
implementation; both return `Any?`.

```kotlin
val anySchema = Zod.any()
val result = anySchema.safeParse(mapOf("anything" to listOf(1, 2, 3))) // Success
```

## Unknown

Accepts any value, but the result stays typed as `Any?`:

```kotlin
val unknownSchema = Zod.unknown()
val result = unknownSchema.safeParse("whatever") // Success
```

## Never

Rejects every value (useful to mark impossible branches):

```kotlin
val neverSchema = Zod.never()
val result = neverSchema.safeParse(42) // Failure
```

## Void

Accepts null values and returns `Unit` (mirrors Zod's `z.void()` which accepts
`undefined`):

```kotlin
val voidSchema = Zod.void()
val result = voidSchema.safeParse(null) // Success with Unit
```

## InstanceOf

Validate that a value is an instance of a given class (reified, no reflection):

```kotlin
val dateSchema = Zod.instanceOf<Date>()
val urlSchema = Zod.instanceOf<URL>()

// Usage
val result1 = dateSchema.safeParse(Date())     // Success
val result2 = dateSchema.safeParse("2026-01-01") // Failure
```

## Nullables

Mark schemas as accepting `null` in addition to the wrapped type. A missing object
property is still required:

```kotlin
val nullableString = Zod.string().nullable()

// Usage
val result1 = nullableString.safeParse("hello") // Success
val result2 = nullableString.safeParse(null)   // Success
val result3 = nullableString.safeParse(42)       // Failure
```

## Optionals

Mark schemas as accepting `null` and missing object properties. The result is `null`
in both cases:

```kotlin
val optionalString = Zod.string().optional()

// Usage
val result1 = optionalString.safeParse("hello") // Success
val result2 = optionalString.safeParse(null)    // Success with null
```

## Defaults

Provide default values for schemas:

```kotlin
val stringWithDefault = Zod.string().default("unknown")
val numberWithDefault = Zod.number().default { 0.0 }

// Usage
val result1 = stringWithDefault.safeParse(null)     // Success with "unknown"
val result2 = stringWithDefault.safeParse("hello")  // Success with "hello"
```