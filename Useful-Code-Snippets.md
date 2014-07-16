### overwrite hotkey.bind

```lua
local realbind = hotkey.bind
function hotkey.bind(mods, key, pressedfn, releasedfn)
    local k = realbind(mods, key, pressedfn, releasedfn)
    -- do moar things; maybe check `mods` and `key` or something
    return k
end
```
(source [#158](https://github.com/sdegutis/hydra/issues/158#issuecomment-49077944))


### send string instead of key

```lua
event.postkey({"cmd"}, "a")
-- optional third argument can be "pressrelease", "press", "release", or nil (defaults to "pressrelease")
```

This can easily be wrapped:

```lua
for i = 1, #str do event.postkey({}, str:sub(i,i)) end
```


(source: [#187](https://github.com/sdegutis/hydra/issues/187#issuecomment-48846004))