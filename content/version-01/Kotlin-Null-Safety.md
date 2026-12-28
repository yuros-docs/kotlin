**`Kotlin-Null-Safety.md`**
```markdown
---
date: 2026-12-24 09:00:00 +0700
title: Kotlin Null Safety
group: KOTLIN TUTORIAL
sorts: 29
terms: programming
owner: Intania Arzaqina
description: Handling nullable and non-nullable types in Kotlin to prevent NullPointerException.
---

## General
Kotlin's type system distinguishes between nullable and non-nullable references to prevent `NullPointerException` at compile time.

## Attribute
- Nullable type `String?`, safe call `?.`, Elvis operator `?:`, not-null assertion `!!`.

## Example
```kotlin
fun main() {
    val name: String? = null
    println(name?.length)
    println(name ?: "Guest")
}
