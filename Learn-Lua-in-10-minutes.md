# Learn Lua in 10 minutes

This guide is for programmers who already know their stuff but just don't know Lua specifically.

The definitive guide is [the official manual](http://www.lua.org/manual/5.2/), which is surprisingly short and readable.

## Scope

Always use `local`:

~~~lua
local a = 1   -- good!
a = 2         -- still good, since 'a' was already defined as a local above

b = 'foobar'  -- BAD! 'b' was never declared, now it's a global. dang.
~~~

Anything you would indent, typically creates a new scope that's gone at the end of the indentation.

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

### Strings

- They're immutable.
- Concatenation is like `'foo' .. 'bar' == 'foobar'`
- No interpolation; use `string.format` instead.
- Subscripting doesn't work; to get a single character, use `mystr:sub(i,i)`.
- Escapes are mostly normal; you may run into oddities, in which case consult the manual.
- Look at `string` module for most string operations.
- The `"foo"` and `'foo'` forms are literally identical.
- To create raw string without having to escape, use the `[[foo\nbar]]`` syntax.

### Tables

~~~lua
local t = {}  -- create new table
t.a = 1       -- sets a key
print(t.a)    -- this prints 1
print(t["a"]) -- this prints 1

foo["a"] = 2  -- another way to set keys
print(t.a)    -- this prints 2
print(t["a"]) -- this prints 2

foo["foo bar"] = 3  -- keys can be any string
print(t["foo bar"]) -- this prints 3
~~~

- Accessing a key that wasn't set gives you `nil`.
- To "delete" a key from a table, just set it to `nil`.

## Control flow

### If/Else

- The `then`s are necessary.
- Newlines aren't.
- They're a statement, not an expression, so you can't return anything from them.
- `expression` passes if it's not `false` or `nil`.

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

### For

There are two forms.

Here's the numbers way:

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

The order of `pairs` isn't defined though.

For sequential tables (with numeric keys), use `ipairs`:

~~~lua
for i, v in ipairs(some_sequential_table) do
  print(i, v) -- prints all keys and values in the table
              -- from 1 to # table
end
~~~
