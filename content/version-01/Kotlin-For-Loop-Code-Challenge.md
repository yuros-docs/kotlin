---
date: 2026-12-24 09:00:00 +0700
title: Kotlin For Loop Code Challenge
group: KOTLIN TUTORIAL
sorts: 13
terms: programming
owner: Intania Arzaqina
description: Kotlin for loops, ranges, and loop code challenge examples.
---

## General
In Kotlin, `for` loops iterate over anything that provides an iterator, such as ranges, arrays, collections, or strings.

## Attribute
- Inclusive range `1..5`, half-open `1 until 5`, `downTo`, `step`, and `withIndex()`.

## Example
```kotlin
fun main() {
    for (i in 1..10 step 2) {
        println("Odd: $i")
    }
    val items = listOf("A", "B", "C")
    for ((index, value) in items.withIndex()) {
        println("$index ->$value")
    }
}
