## Hydra library

~~~lua
hydra.showabout()
hydra.fileexists(path) -- returns exists, isdir
hydra.resourcesdir
hydra.reload()
hydra.require(userfile) -- i.e. "foo" loads ~/.hydra/foo.lua

hydra.alert(...) = hydra.alert.show(...)
hydra.alert.show(str, seconds = 2.0)

hydra.repl.show()

hydra.app.runningapps()
hydra.app.launchorfocus(name)
hydra.app.appforpid(pid)
hydra.app.appsforbundleid()
hydra.app:allwindows()
hydra.app:visiblewindows()
hydra.app:activate()
hydra.app:title()
hydra.app:show()
hydra.app:hide()
hydra.app:kill()
hydra.app:kill9()
hydra.app:ishidden()
hydra.app:bundleid()
hydra.app.pid

hydra.autolaunch.get() -- i.e. launch at login
hydra.autolaunch.set(bool)

hydra.geometry.rectmidpoint(r)
hydra.geometry.intersectionrect(r1, r2)
hydra.geometry.rotate(point, aroundpoint, ntimes = 1) -- counter-clockwise
hydra.geometry.hypot(p)
hydra.geometry.rect(x, y, w, h)
hydra.geometry.point(x, y)
hydra.geometry.size(w, h)

hydra.hotkey(mods, key, fn)  -- mods: ["cmd", "ctrl", "alt", "shift"]
                             -- key: 1-char strings; "F1", "Enter", ...
                             -- mods and keys are case-insensitive
hydra.hotkey:enable()   -- returns self for convenience
hydra.hotkey:disable()  -- returns self for convenience
hydra.hotkey.keys       -- any hotkey that's ever been registered

hydra.menu.show(fn) -- must return an ordered table of menu-rows with keys:
                    --   title, fn, checked (optional), disabled (optional)
hydra.menu.hide()

hydra.mouse.get() -- returns point
hydra.mouse.set(point)

hydra.pathwatcher(path, fn) -- returns pathwatcher
hydra.pathwatcher:start()
hydra.pathwatcher:stop()

hydra.screen.allscreens()
hydra.screen.mainscreen()
hydra.screen:frame()
hydra.screen:visibleframe()
hydra.screen:frame_including_dock_and_menu()
hydra.screen:frame_without_dock_or_menu()
hydra.screen:next()
hydra.screen:previous()

hydra.timer.doafter(sec, fn)
hydra.timer(sec, fn) -- returns new timer
hydra.timer:start()
hydra.timer:stop()

hydra.fn.map(t, fn)
hydra.fn.filter(t, fn)
hydra.fn.contains(t, el)
hydra.fn.indexof(t, el)
hydra.fn.concat(t1, t2) -- mutates t1
hydra.fn.mapcat(t, fn)
hydra.fn.reduce(t, fn)

hydra.window.allwindows()
hydra.window.focusedwindow()
hydra.window.visiblewindows()
hydra.window.visible_windows_sorted_by_recency() -- experimental
hydra.window:focus()
hydra.window:size()
hydra.window:topleft()
hydra.window:frame()
hydra.window:setsize(s)
hydra.window:settopleft(tl)
hydra.window:setframe(f)
hydra.window:isvisible()
hydra.window:isstandard() -- i.e. not weird
hydra.window:isminimized()
hydra.window:minimize()
hydra.window:unminimize()
hydra.window:otherwindows_samescreen()
hydra.window:otherwindows_allscreens()
hydra.window:app()
hydra.window:title()
hydra.window:maximize()
hydra.window:screen()
hydra.window:subrole()
hydra.window:role()
~~~

## Lua standard library

Global variables
- [_G](http://www.lua.org/manual/5.2/manual.html#pdf-_G)
- [_VERSION](http://www.lua.org/manual/5.2/manual.html#pdf-_VERSION)

Top-level functions
- [assert](http://www.lua.org/manual/5.2/manual.html#pdf-assert)
- [collectgarbage](http://www.lua.org/manual/5.2/manual.html#pdf-collectgarbage)
- [dofile](http://www.lua.org/manual/5.2/manual.html#pdf-dofile)
- [error](http://www.lua.org/manual/5.2/manual.html#pdf-error)
- [getmetatable](http://www.lua.org/manual/5.2/manual.html#pdf-getmetatable)
- [ipairs](http://www.lua.org/manual/5.2/manual.html#pdf-ipairs)
- [load](http://www.lua.org/manual/5.2/manual.html#pdf-load)
- [loadfile](http://www.lua.org/manual/5.2/manual.html#pdf-loadfile)
- [next](http://www.lua.org/manual/5.2/manual.html#pdf-next)
- [pairs](http://www.lua.org/manual/5.2/manual.html#pdf-pairs)
- [pcall](http://www.lua.org/manual/5.2/manual.html#pdf-pcall)
- [print](http://www.lua.org/manual/5.2/manual.html#pdf-print)
- [rawequal](http://www.lua.org/manual/5.2/manual.html#pdf-rawequal)
- [rawget](http://www.lua.org/manual/5.2/manual.html#pdf-rawget)
- [rawlen](http://www.lua.org/manual/5.2/manual.html#pdf-rawlen)
- [rawset](http://www.lua.org/manual/5.2/manual.html#pdf-rawset)
- [require](http://www.lua.org/manual/5.2/manual.html#pdf-require)
- [select](http://www.lua.org/manual/5.2/manual.html#pdf-select)
- [setmetatable](http://www.lua.org/manual/5.2/manual.html#pdf-setmetatable)
- [tonumber](http://www.lua.org/manual/5.2/manual.html#pdf-tonumber)
- [tostring](http://www.lua.org/manual/5.2/manual.html#pdf-tostring)
- [type](http://www.lua.org/manual/5.2/manual.html#pdf-type)
- [xpcall](http://www.lua.org/manual/5.2/manual.html#pdf-xpcall)

bit32
- [bit32.arshift](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.arshift)
- [bit32.band](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.band)
- [bit32.bnot](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.bnot)
- [bit32.bor](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.bor)
- [bit32.btest](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.btest)
- [bit32.bxor](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.bxor)
- [bit32.extract](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.extract)
- [bit32.lrotate](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.lrotate)
- [bit32.lshift](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.lshift)
- [bit32.replace](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.replace)
- [bit32.rrotate](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.rrotate)
- [bit32.rshift](http://www.lua.org/manual/5.2/manual.html#pdf-bit32.rshift)

coroutine
- [coroutine.create](http://www.lua.org/manual/5.2/manual.html#pdf-coroutine.create)
- [coroutine.resume](http://www.lua.org/manual/5.2/manual.html#pdf-coroutine.resume)
- [coroutine.running](http://www.lua.org/manual/5.2/manual.html#pdf-coroutine.running)
- [coroutine.status](http://www.lua.org/manual/5.2/manual.html#pdf-coroutine.status)
- [coroutine.wrap](http://www.lua.org/manual/5.2/manual.html#pdf-coroutine.wrap)
- [coroutine.yield](http://www.lua.org/manual/5.2/manual.html#pdf-coroutine.yield)

debug
- [debug.debug](http://www.lua.org/manual/5.2/manual.html#pdf-debug.debug)
- [debug.getuservalue](http://www.lua.org/manual/5.2/manual.html#pdf-debug.getuservalue)
- [debug.gethook](http://www.lua.org/manual/5.2/manual.html#pdf-debug.gethook)
- [debug.getinfo](http://www.lua.org/manual/5.2/manual.html#pdf-debug.getinfo)
- [debug.getlocal](http://www.lua.org/manual/5.2/manual.html#pdf-debug.getlocal)
- [debug.getmetatable](http://www.lua.org/manual/5.2/manual.html#pdf-debug.getmetatable)
- [debug.getregistry](http://www.lua.org/manual/5.2/manual.html#pdf-debug.getregistry)
- [debug.getupvalue](http://www.lua.org/manual/5.2/manual.html#pdf-debug.getupvalue)
- [debug.setuservalue](http://www.lua.org/manual/5.2/manual.html#pdf-debug.setuservalue)
- [debug.sethook](http://www.lua.org/manual/5.2/manual.html#pdf-debug.sethook)
- [debug.setlocal](http://www.lua.org/manual/5.2/manual.html#pdf-debug.setlocal)
- [debug.setmetatable](http://www.lua.org/manual/5.2/manual.html#pdf-debug.setmetatable)
- [debug.setupvalue](http://www.lua.org/manual/5.2/manual.html#pdf-debug.setupvalue)
- [debug.traceback](http://www.lua.org/manual/5.2/manual.html#pdf-debug.traceback)
- [debug.upvalueid](http://www.lua.org/manual/5.2/manual.html#pdf-debug.upvalueid)
- [debug.upvaluejoin](http://www.lua.org/manual/5.2/manual.html#pdf-debug.upvaluejoin)

file
- [file:close](http://www.lua.org/manual/5.2/manual.html#pdf-file:close)
- [file:flush](http://www.lua.org/manual/5.2/manual.html#pdf-file:flush)
- [file:lines](http://www.lua.org/manual/5.2/manual.html#pdf-file:lines)
- [file:read](http://www.lua.org/manual/5.2/manual.html#pdf-file:read)
- [file:seek](http://www.lua.org/manual/5.2/manual.html#pdf-file:seek)
- [file:setvbuf](http://www.lua.org/manual/5.2/manual.html#pdf-file:setvbuf)
- [file:write](http://www.lua.org/manual/5.2/manual.html#pdf-file:write)

io
- [io.close](http://www.lua.org/manual/5.2/manual.html#pdf-io.close)
- [io.flush](http://www.lua.org/manual/5.2/manual.html#pdf-io.flush)
- [io.input](http://www.lua.org/manual/5.2/manual.html#pdf-io.input)
- [io.lines](http://www.lua.org/manual/5.2/manual.html#pdf-io.lines)
- [io.open](http://www.lua.org/manual/5.2/manual.html#pdf-io.open)
- [io.output](http://www.lua.org/manual/5.2/manual.html#pdf-io.output)
- [io.popen](http://www.lua.org/manual/5.2/manual.html#pdf-io.popen)
- [io.read](http://www.lua.org/manual/5.2/manual.html#pdf-io.read)
- [io.stderr](http://www.lua.org/manual/5.2/manual.html#pdf-io.stderr)
- [io.stdin](http://www.lua.org/manual/5.2/manual.html#pdf-io.stdin)
- [io.stdout](http://www.lua.org/manual/5.2/manual.html#pdf-io.stdout)
- [io.tmpfile](http://www.lua.org/manual/5.2/manual.html#pdf-io.tmpfile)
- [io.type](http://www.lua.org/manual/5.2/manual.html#pdf-io.type)
- [io.write](http://www.lua.org/manual/5.2/manual.html#pdf-io.write)

math
- [math.abs](http://www.lua.org/manual/5.2/manual.html#pdf-math.abs)
- [math.acos](http://www.lua.org/manual/5.2/manual.html#pdf-math.acos)
- [math.asin](http://www.lua.org/manual/5.2/manual.html#pdf-math.asin)
- [math.atan](http://www.lua.org/manual/5.2/manual.html#pdf-math.atan)
- [math.atan2](http://www.lua.org/manual/5.2/manual.html#pdf-math.atan2)
- [math.ceil](http://www.lua.org/manual/5.2/manual.html#pdf-math.ceil)
- [math.cos](http://www.lua.org/manual/5.2/manual.html#pdf-math.cos)
- [math.cosh](http://www.lua.org/manual/5.2/manual.html#pdf-math.cosh)
- [math.deg](http://www.lua.org/manual/5.2/manual.html#pdf-math.deg)
- [math.exp](http://www.lua.org/manual/5.2/manual.html#pdf-math.exp)
- [math.floor](http://www.lua.org/manual/5.2/manual.html#pdf-math.floor)
- [math.fmod](http://www.lua.org/manual/5.2/manual.html#pdf-math.fmod)
- [math.frexp](http://www.lua.org/manual/5.2/manual.html#pdf-math.frexp)
- [math.huge](http://www.lua.org/manual/5.2/manual.html#pdf-math.huge)
- [math.ldexp](http://www.lua.org/manual/5.2/manual.html#pdf-math.ldexp)
- [math.log](http://www.lua.org/manual/5.2/manual.html#pdf-math.log)
- [math.max](http://www.lua.org/manual/5.2/manual.html#pdf-math.max)
- [math.min](http://www.lua.org/manual/5.2/manual.html#pdf-math.min)
- [math.modf](http://www.lua.org/manual/5.2/manual.html#pdf-math.modf)
- [math.pi](http://www.lua.org/manual/5.2/manual.html#pdf-math.pi)
- [math.pow](http://www.lua.org/manual/5.2/manual.html#pdf-math.pow)
- [math.rad](http://www.lua.org/manual/5.2/manual.html#pdf-math.rad)
- [math.random](http://www.lua.org/manual/5.2/manual.html#pdf-math.random)
- [math.randomseed](http://www.lua.org/manual/5.2/manual.html#pdf-math.randomseed)
- [math.sin](http://www.lua.org/manual/5.2/manual.html#pdf-math.sin)
- [math.sinh](http://www.lua.org/manual/5.2/manual.html#pdf-math.sinh)
- [math.sqrt](http://www.lua.org/manual/5.2/manual.html#pdf-math.sqrt)
- [math.tan](http://www.lua.org/manual/5.2/manual.html#pdf-math.tan)
- [math.tanh](http://www.lua.org/manual/5.2/manual.html#pdf-math.tanh)

os
- [os.clock](http://www.lua.org/manual/5.2/manual.html#pdf-os.clock)
- [os.date](http://www.lua.org/manual/5.2/manual.html#pdf-os.date)
- [os.difftime](http://www.lua.org/manual/5.2/manual.html#pdf-os.difftime)
- [os.execute](http://www.lua.org/manual/5.2/manual.html#pdf-os.execute)
- [os.exit](http://www.lua.org/manual/5.2/manual.html#pdf-os.exit)
- [os.getenv](http://www.lua.org/manual/5.2/manual.html#pdf-os.getenv)
- [os.remove](http://www.lua.org/manual/5.2/manual.html#pdf-os.remove)
- [os.rename](http://www.lua.org/manual/5.2/manual.html#pdf-os.rename)
- [os.setlocale](http://www.lua.org/manual/5.2/manual.html#pdf-os.setlocale)
- [os.time](http://www.lua.org/manual/5.2/manual.html#pdf-os.time)
- [os.tmpname](http://www.lua.org/manual/5.2/manual.html#pdf-os.tmpname)

package
- [package.config](http://www.lua.org/manual/5.2/manual.html#pdf-package.config)
- [package.cpath](http://www.lua.org/manual/5.2/manual.html#pdf-package.cpath)
- [package.loaded](http://www.lua.org/manual/5.2/manual.html#pdf-package.loaded)
- [package.loadlib](http://www.lua.org/manual/5.2/manual.html#pdf-package.loadlib)
- [package.path](http://www.lua.org/manual/5.2/manual.html#pdf-package.path)
- [package.preload](http://www.lua.org/manual/5.2/manual.html#pdf-package.preload)
- [package.searchers](http://www.lua.org/manual/5.2/manual.html#pdf-package.searchers)
- [package.searchpath](http://www.lua.org/manual/5.2/manual.html#pdf-package.searchpath)

string
- [string.byte](http://www.lua.org/manual/5.2/manual.html#pdf-string.byte)
- [string.char](http://www.lua.org/manual/5.2/manual.html#pdf-string.char)
- [string.dump](http://www.lua.org/manual/5.2/manual.html#pdf-string.dump)
- [string.find](http://www.lua.org/manual/5.2/manual.html#pdf-string.find)
- [string.format](http://www.lua.org/manual/5.2/manual.html#pdf-string.format)
- [string.gmatch](http://www.lua.org/manual/5.2/manual.html#pdf-string.gmatch)
- [string.gsub](http://www.lua.org/manual/5.2/manual.html#pdf-string.gsub)
- [string.len](http://www.lua.org/manual/5.2/manual.html#pdf-string.len)
- [string.lower](http://www.lua.org/manual/5.2/manual.html#pdf-string.lower)
- [string.match](http://www.lua.org/manual/5.2/manual.html#pdf-string.match)
- [string.rep](http://www.lua.org/manual/5.2/manual.html#pdf-string.rep)
- [string.reverse](http://www.lua.org/manual/5.2/manual.html#pdf-string.reverse)
- [string.sub](http://www.lua.org/manual/5.2/manual.html#pdf-string.sub)
- [string.upper](http://www.lua.org/manual/5.2/manual.html#pdf-string.upper)

table
- [table.concat](http://www.lua.org/manual/5.2/manual.html#pdf-table.concat)
- [table.insert](http://www.lua.org/manual/5.2/manual.html#pdf-table.insert)
- [table.pack](http://www.lua.org/manual/5.2/manual.html#pdf-table.pack)
- [table.remove](http://www.lua.org/manual/5.2/manual.html#pdf-table.remove)
- [table.sort](http://www.lua.org/manual/5.2/manual.html#pdf-table.sort)
- [table.unpack](http://www.lua.org/manual/5.2/manual.html#pdf-table.unpack)