# Intersections

## Object Intersections

Validate values that must satisfy multiple schemas. When both sides are object schemas,
`Zod.intersection` merges their shapes into a single object schema (later definitions
win for duplicate keys):

```kotlin
val personSchema = Zod.objectSchema<Person>({
    string("name", Zod.string())
}) { map ->
    Person(name = map["name"] as String)
}

val employeeSchema = Zod.objectSchema<Employee>({
    string("employeeId", Zod.string())
}) { map ->
    Employee(employeeId = map["employeeId"] as String)
}

val personEmployeeSchema = Zod.intersection(personSchema, employeeSchema)

val result = personEmployeeSchema.safeParse(
    mapOf("name" to "Ada", "employeeId" to "E-1")
)
// Success with Map<String, Any?>
```

## General Intersections

For non-object schemas, the result is a `ZodIntersection<T, U>` whose parsed value is a
`Pair<T, U>` containing both validated values:

```kotlin
val nameAndEmail = Zod.intersection(
    Zod.string().min(2),
    Zod.string().email()
)

val result = nameAndEmail.safeParse("ada@example.com")
if (result is ZodResult.Success) {
    println(result.data.first)  // "ada@example.com"
    println(result.data.second) // "ada@example.com"
}
```
