# Learn Lua in 10 minutes

This guide is for programmers who already know their stuff but just don't know Lua specifically.

## Data types

| Type      | Description                                           |
|-----------|-------------------------------------------------------|
| nil       | just `nil`                                            |
| boolean   | `true` and `false`                                    |
| number    | all numbers, represented by a C `double`              |
| string    | `"foo"` or `'bar'` or `[[baz]]`                       |
| function  | first-class value, always a closure                   |
| table     | key-value store; also used for arrays and user-types  |
| userdata  | stuff only C code can create and modify               |
| thread    | dunno, never use them; I think it's for coroutines    |

## Control flow

 