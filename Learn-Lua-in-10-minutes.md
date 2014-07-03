# Learn Lua in 10 minutes

This guide is for programmers who already know their stuff but just don't know Lua specifically.

The definitive guide is the official manual, which is surprisingly short and readable: http://www.lua.org/manual/5.2/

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

#### if

Here's the gist of it. The `then`s are necessary. Newlines aren't. They're a statement, not an expression, so you can't return anything from them.

~~~lua
if expression then
  -- code
elseif another_expression then
  -- more code
else
  -- yet more code
end

if expression then do_stuff() else do_other_stuff() end
~~~

#### for

There are two forms. Here's the numbers way:

~~~lua
for i = 1, 10 do
  print(i) -- prints 1 through 10
end

for i = 10, 1, -1 do
  print(i) -- prints 10 through 1
end
~~~

Here's the other way:

~~~lua
for k, v in pairs(some_table) do
  print(k, v) -- prints all keys and values in the table
end
~~~

The order of `pairs` isn't defined though. For arrays, use `ipairs`.

~~~lua
for i, v in ipairs(some_sequential_table) do
  print(i, v) -- prints all keys and values in the table
              -- from 1 to # table
end
~~~
