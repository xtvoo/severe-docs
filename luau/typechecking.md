# Typechecking

## Type inference modes
There are three modes currently available. They must be annotated on the top few lines among the comments.
- `--!nocheck`
- `--!nonstrict` (default)
- `--!strict`

`nocheck` mode will simply not start the type inference engine whatsoever.

As for the other two, they are largely similar but with one important difference: in nonstrict mode, we infer `any` for most of the types if we couldn’t figure it out early enough.

## Structural type system
Luau’s type system is structural by default, which is to say that we inspect the shape of two tables to see if they are similar enough. This was the obvious choice because Lua 5.1 is inherently structural.

```lua
type A = {x: number, y: number, z: number?}
type B = {x: number, y: number, z: number}
local a1: A = {x = 1, y = 2} -- ok
local b1: B = {x = 1, y = 2, z = 3} -- ok
local a2: A = b1 -- ok
local b2: B = a1 -- not ok
```

## Builtin types
The Luau VM supports 10 primitive types: `nil`, `string`, `number`, `boolean`, `table`, `function`, `thread`, `userdata`, `vector`, and `buffer`. Of these, `table` and `function` are not represented by name, but have their dedicated syntax as covered in this syntax document, `userdata` is represented by concrete types, while `vector` is not representable by name at all; other types can be specified by their name.

The type checker also provides the builtin types `unknown`, `never`, and `any`.

There’s a special case where we intentionally avoid inferring `nil`. It’s a good thing because it’s never useful for a local variable to always be `nil`, thereby permitting you to assign things to it for Luau to infer that instead.

### unknown type
`unknown` is also said to be the top type, that is it’s a union of all types.
Unlike `any`, `unknown` will not allow itself to be used as a different type!
In order to turn a variable of type `unknown` into a different type, you must apply type refinements on that variable.

### never type
`never` is also said to be the bottom type, meaning there doesn’t exist a value that inhabits the type `never`. In fact, it is the dual of `unknown`. `never` is useful in many scenarios, and one such use case is when type refinements proves it impossible.

### any type
`any` is just like `unknown`, except that it allows itself to be used as an arbitrary type without further checks or annotations. Essentially, it’s an opt-out from the type system entirely.

## Function types
In strict mode, the inferred type of a function can be `<A>(A) -> A` (generics), whereas in nonstrict we infer `(any) -> any`. Similarly, we can infer the types of the parameters with ease.
