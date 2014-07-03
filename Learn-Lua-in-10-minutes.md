# Learn Lua in 10 minutes

This guide is for programmers who already know their stuff but just don't know Lua specifically.

## Data types

- nil: just `nil`
- boolean: `true` and `false`
- number: all numbers are represented by a C `double`
- string: `"foo"`, `'bar'`, `[[baz]]`
- function: first-class value, always a closure; created in a few ways, see below
- table: key-value store; the only structural data type; used for hash-maps, arrays, and user-types
- userdata: stuff only C can create and modify; you don't really touch this
- thread: dunno, never use them; I think it's for coroutines

## Control flow

 