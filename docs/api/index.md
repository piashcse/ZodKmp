# API Reference

All schemas are created from the `Zod` object, then validated with `safeParse` or
`parse`. This page is a map of the API; follow the links for details and examples.

## Where to look

| I want to validate… | Page |
| --- | --- |
| Strings, numbers, booleans, dates, literals, nullables | [Primitives](primitives.md) |
| Objects, nested objects, `pick` / `omit` / `partial` | [Objects](objects.md) |
| Arrays, sets, tuples, maps, records | [Collections](collections.md) |
| Values matching one of several schemas | [Unions](unions.md) |
| Enum values | [Enums](enums.md) |
| Values satisfying multiple schemas | [Intersections](intersections.md) |
| Transformed or preprocessed values | [Transformations](transformations.md) |
| Custom rules and async checks | [Refinements](refinements.md) |
| Errors, results, JSON and localization | [Errors and results](errors.md) |

## Quick reference

```kotlin
// Primitives
Zod.string(); Zod.number(); Zod.boolean(); Zod.date(); Zod.long()
Zod.nullType(); Zod.undefined(); Zod.any(); Zod.unknown()
Zod.never(); Zod.void(); Zod.literal("value")

// Coercion (accept strings / ISO dates)
Zod.coerce.number(); Zod.coerce.boolean(); Zod.coerce.long(); Zod.coerce.date()

// Objects and collections
Zod.objectSchema<User>({ string("name") }) { map -> /* construct */ }
Zod.array(schema); Zod.set(schema); Zod.tuple(schemaA, schemaB)
Zod.map(keySchema, valueSchema); Zod.record(valueSchema)

// Composition
Zod.union(a, b); Zod.discriminatedUnion<Animal>("type", dog, cat)
Zod.intersection(a, b); Zod.lazy { recursiveSchema }

// Wrappers and transforms
schema.optional(); schema.nullable(); schema.default(value)
schema.transform { value }; schema.refine({ value }) { "message" }
schema.refineSuspend({ value }) { "message" }
schema.pipe(nextSchema); schema.catch(fallback)
```

## Related guides

- [Advanced Usage](../advanced-usage.md) — recursion, async checks, JSON interop and JSON Schema.
- [Code Generation](../codegen.md) — generate schemas from `@ZodModel` data classes.
