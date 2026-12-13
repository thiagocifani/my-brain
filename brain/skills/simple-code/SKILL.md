---
name: simple-code
description: Code style rules favoring simplicity, small methods and refactoring. Use when writing, refactoring or reviewing any code, and before committing.
---

# Simple code

Simple is always better. Code is read far more often than it is written, so write the version that is easiest to read.

## Rules

- **Small methods.** A method does one thing at one level of abstraction. When it needs a comment to separate its parts, extract those parts.
- **No verbose code.** Say it once, in the shortest form that stays clear. Remove dead code, needless variables and comments that repeat the code.
- **Clear names.** A name states what the thing is or does, so the reader does not have to open it.
- **No speculative design.** Build what the ticket needs. No options, hooks or abstractions for imagined future uses.
- **Refactor in small steps** with the tests green, and keep refactoring commits separate from behavior changes.

## Code smells to remove

| Smell | Refactoring |
|---|---|
| Long method | Extract method |
| Large class, or a class with several reasons to change | Extract class or service object |
| Long parameter list | Introduce parameter object |
| Duplicated code | Extract and reuse, once the duplication is real (third occurrence) |
| Feature envy (a method mostly using another object's data) | Move method |
| Nested conditionals | Guard clauses; replace conditional with polymorphism when it keeps growing |
| Primitive obsession | Introduce a value object |
| Fat controller or business rules in a callback | Move to a service object |

## Lint

Run the project's linter and formatter before every push, and fix what they report instead of disabling rules. Lint also runs in CI on every push and PR.
