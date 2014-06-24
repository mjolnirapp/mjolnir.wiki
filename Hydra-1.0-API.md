## Hydra API

~~~lua
api.call(fn, ...) -> ... -- Just like pcall, except that failures are handled using api.errorhandler
api.douserfile(name) -- Convenience wrapper around dofile() and api.userfile(name)
api.errorhandler = function(err) -- Error handler for api.call; intended for you to set, not for third party libs
api.reload() -- Reloads your init-file. Makes sure to clear any state that makes sense to clear (hotkeys, pathwatchers, etc).
api.resourcesdir -> string -- The location of the built-in lua source files.
api.userfile(name) -- Returns the full path to the file ~/.hydra/{name}.lua
api.uuid() -> string -- Returns a UUID as a string

api.alert(str, seconds = 2) -- Shows a message in large words briefly in the middle of the screen.
api.fileexists(path) -> exists, isdir -- Checks if a file exists, and whether it's a directory.
api.focushydra() -- Makes Hydra the currently focused app; useful in combination with textgrids.
api.showabout() -- Displays the standard OS X about panel; implicitly focuses Hydra.

api.app.appforpid(pid) -> app or nil -- Returns the running app for the given pid, if it exists.
api.app.appsforbundleid(bundleid) -> app[] -- Returns any running apps that have the given bundleid.
api.app.launchorfocus(name) -- Launches the app with the given name, or activates it if it's already running.
api.app.runningapps() -> app[] -- Returns all running apps.
api.app:activate() -> bool -- Tries to activate the app (make it focused) and returns its success.
api.app:allwindows() -> window[] -- Returns all open windows owned by the given app.
api.app:bundleid() -> string -- Returns the bundle identifier of the app.
api.app:hide() -- Hides the app (and all its windows).
api.app:ishidden() -> bool -- Returns whether the app is currently hidden.
api.app:kill() -- Tries to terminate the app.
api.app:kill9() -- Assuredly terminates the app.
api.app:show() -- Unhides the app (and all its windows) if it's hidden. Yeah, this method name should probably be renamed.
api.app:title() -> string -- Returns the localized name of the app (in UTF8).
api.app:visiblewindows() -> win[] -- Returns only the app's windows that are visible.

api.autolaunch.get() -> bool -- Returns whether Hydra launches when you login.
api.autolaunch.set(bool) -- Sets whether Hydra launches when you login.

api.fn.concat(t1, t2) -- Adds all elements of t2 to the end of t1.
api.fn.contains(t, el) -> bool -- Returns whether a table contains a given element.
api.fn.filter(t, fn) -> t -- Returns a table of the elements in t in which t(el) is truthy.
api.fn.indexof(t, el) -> int or nil -- Returns the index of a given element in a table, or nil if not found.
api.fn.map(t, fn) -> t -- Returns a table of the results of t(el) on every el in t.
api.fn.mapcat(t, fn) -> t2 -- Runs fn(el) for every el in t, and assuming the results are tables, combines them into a new table.
api.fn.reduce(t, fn) -> t2 -- Runs fn(el1, el2) for every el in t, then fn(result, el3), etc, until there's only one left.

api.geometry.hypot(point) -> number -- Returns hypotenuse of a line defined from 0,0 to point.
api.geometry.intersectionrect(rect1, rect2) -> rect3 -- Returns the intersection of two rects as a new rect.
api.geometry.point(x, y) -> point -- Convenience function for creating a point-table.
api.geometry.rect(x, y, w, y) -> rect -- Convenience function for creating a rect-table.
api.geometry.rectmidpoint(r) -> point -- Returns the midpoint of a rect.
api.geometry.rotateccw(point, aroundpoint, ntimes = 1) -> point -- Rotates a point around another point N times.
api.geometry.size(w, h) -> size -- Convenience function for creating a size-table.

api.hotkey.bind(...) -> hotkey -- Shortcut for: return api.hotkey.new(...):enable()
api.hotkey.disableall() -- Disables all hotkeys; automatically called when user config reloads.
api.hotkey.new(mods, key, fn) -> hotkey -- Creates a new hotkey that can be enabled. Mods is a table containing any of the elements {cmd, ctrl, alt, shift}. Key may be any 1-character string, or 'F1', 'Enter', etc. Both are case-insensitive. The hotkey has the public fields: key, mods, fn.
api.hotkey:disable() -> self -- Disables the given hotkey; does not remove it from api.hotkey.keys.
api.hotkey:enable() -> hotkey -- Registers the hotkey's fn as the callback when the user presses key while holding mods.

api.log.addhandler(fn(str)) -> index -- Registers a function to handle new log lines.
api.log.lines = {} -- List of lines logged so far; caps at api.log.maxlines. You may clear it by setting it to {} yourself.
api.log.maxlines = 500 -- Maximum number of lines to be logged.
api.log.removehandler(index) -- Unregisters a function that handles new log lines.
api.log.show() -> textgrid -- Opens a textgrid that can browse all logs.

api.menu.hide() -- Hides Hydra's menubar icon.
api.menu.show(fn() -> itemstable) -- Shows Hyra's menubar icon. The function should return a table of tables with keys: title, fn, checked (optional), disabled (optional)

api.mouse.get() -> point -- Returns the current location of the mouse on the current screen as a point.
api.mouse.set(point) -- Moves the mouse to the given location on the current screen.

api.notify.register(tag, fn()) -> id -- Registers a function to be called when an Apple notification with the given tag is clicked.
api.notify.show(title, subtitle, text, tag) -- Show an Apple notification. Tag is a unique string that identifies this notification, and will be passed to api.notify.clicked() if the notification is clicked. None of the strings are optional, though they may each be blank.
api.notify.unregister(id) -- Unregisters a function to no longer be called when an Apple notification with the given tag is clicked.
api.notify.unregisterall() -- Unregisters all functions registered for notification-clicks; called automatically when user config reloads.

api.pathwatcher.new(path, fn()) -- Returns a new pathwatcher that can be started and stopped. Contains fields: path, fn.
api.pathwatcher.stopall() -- Calls p:stop() for all started pathwatchers; called automatically when user config reloads.
api.pathwatcher:start() -- Registers pathwatcher's fn as a callback when pathwatcher's path or any descendent changes.
api.pathwatcher:stop() -- Unregisters pathwatcher's fn so it won't be called again until the pathwatcher is restarted.

api.repl.open() -> textgrid -- Opens a (primitive) REPL that has full access to Hydra's API

api.screen.allscreens() -> screen[] -- Returns all the screens there are.
api.screen.frame(screen) -> rect -- Returns a screen's frame in its own coordinate space.
api.screen.mainscreen() -> screen -- Returns the 'main' screen, i.e. the one containing the currently focused window.
api.screen.settint(redarray, greenarray, bluearray) -- Set the tint on a screen; experimental.
api.screen.visibleframe(screen) -> rect -- Returns a screen's frame in its own coordinate space, without the dock or menu.
api.screen:frame_including_dock_and_menu() -> rect -- Returns the screen's rect in absolute coordinates, including the dock and menu.
api.screen:frame_without_dock_or_menu() -> rect -- Returns the screen's rect in absolute coordinates, without the dock or menu.
api.screen:next() -> screen -- Returns the screen 'after' this one; I have no idea how they're ordered though.
api.screen:previous() -> screen -- Returns the screen 'before' this one; I have no idea how they're ordered though.

api.textgrid.closeall() -- Closes all non-protected textgrids; called automatically when user config is reloaded.
api.textgrid.open() -> textgrid -- Opens a new textgrid window.
api.textgrid.textgrids = {} -- All currently open textgrid windows; do not mutate this at all.
api.textgrid:clear(bg) -- Clears the textgrid and sets its background color to bg, a CSS-like string.
api.textgrid:close() -- Closes the given textgrid window.
api.textgrid:closed = function() -- Calls the given function when the textgrid is closed. Defaults to nil.
api.textgrid:focus() -- Brings the textgrid to front and focuses it; implicitly focuses Hydra.
api.textgrid:getfont() -> name, pointsize -- Gets the name and pointsize currently used in the textgrid.
api.textgrid:getsize() -> size -- Returns the size (nubmer of rows and columns) as a size-table with keys {x,y}.
api.textgrid:keydown = function(t) -- Calls the given function when a key is pressed in the focused textgrid. The table t contains keys {ctrl, alt, cmd, key}. Defaults to nil.
api.textgrid:livelong() -- Prevents the textgrid from closing when your config is reloaded.
api.textgrid:resize(size) -- Resizes the textgrid to the number of rows and columns given in the size-table with keys {x,y}.
api.textgrid:resized = function() -- Calls the given function when the textgrid is resized. Defaults to nil.
api.textgrid:set(char, x, y, fg, bg) -- Sets the given character in the given position, where char is a UTF8 character thingy, x and y are grid spaces, fg and bg are CSS-like strings.
api.textgrid:settitle(title) -- Changes the title of the textgrid window.
api.textgrid:usefont(name, pointsize) -- Sets the new font of the textgrid, potentially changing its visible size (no resize event is fired).

api.timer.days(n) -> sec -- Returns the number of days in seconds.
api.timer.doafter(sec, fn()) -- Runs the function after sec seconds.
api.timer.hours(n) -> sec -- Returns the number of hours in seconds.
api.timer.minutes(n) -> sec -- Returns the number of minutes in seconds.
api.timer.new(seconds, fn) -> timer -- Creates a new timer that can be started. Has the fields: seconds, fn.
api.timer.runonce(fn()) -- Runs the function exactly once in the entire lifespan of Hydra; reset only when you quit/restart.
api.timer.seconds(n) -> sec -- Returns the number of seconds in seconds.
api.timer.stopall() -- Stops all running timers; called automatically when user config reloads.
api.timer.weeks(n) -> sec -- Returns the number of weeks in seconds.
api.timer:start() -> timer -- Begins to execute timer.fn every timer.seconds; calling this does not cause an initial firing of the timer immediately.
api.timer:stop() -> timer -- Stops the timer's fn from getting called until started again.

api.updates.available = function(newversion, currentversion, changelog) -- Called when an update is avaiable, determined by api.updates.check(). Default implementation pushes a notification about it with the tag 'showupdate'.
api.updates.check() -- Checks (over the internet) for an update. If one is available, calls api.updates.available(newversion, currentversion, changelog).
api.updates.install() -- Installs the update, if it was made available by api.updates.check(); restarts the app.
api.updates.notyet = function() -- Called when no update is avaiable, determined by api.updates.check(); default implementation does nothing.

api.window.allwindows() -> win[] -- Returns all windows
api.window.focusedwindow() -> window -- Returns the focused window, or nil.
api.window.visible_windows_sorted_by_recency() -> win[] -- Experimental.
api.window.visiblewindows() -> win[] -- Get all windows on all screens that match api.window.isvisible.
api.window:app() -> app -- Returns the app that the window belongs to.
api.window:becomemain() -> bool -- Make this window the main window of the given application; deos not implicitly focus the app.
api.window:focus() -> bool -- Try to make this window focused.
api.window:focuswindow_east() -- Focus the first focus-able window to the east of this one.
api.window:focuswindow_north() -- Focus the first focus-able window to the north of this one.
api.window:focuswindow_south() -- Focus the first focus-able window to the south of this one.
api.window:focuswindow_west() -- Focus the first focus-able window to the west of this one.
api.window:frame() -> rect -- Get the frame of the window in absolute coordinates.
api.window:isminimized() -> bool -- True if the window is currently minimized in the dock.
api.window:isstandard() -> bool -- True if the window's subrole indicates it's 'a standard window'.
api.window:isvisible() -> bool -- True if the app is not hidden, not minimized, and is a standard window
api.window:maximize() -- Make this window fill the whole screen its on, without covering the dock or menu.
api.window:minimize() -- Minimizes the window.
api.window:otherwindows_allscreens() -> win[] -- Get every window except this one.
api.window:otherwindows_samescreen() -> win[] -- Get other windows on the same screen as self.
api.window:role() -> string -- Returns the role of the window, whatever that means.
api.window:screen() -- Get the screen this window is mostly on.
api.window:setframe(rect) -- Set the frame of the window in absolute coordinates.
api.window:setsize(size) -- Resizes the window.
api.window:settopleft(point) -- Moves the window to the given point in absolute coordinate.
api.window:size() -> size -- The size of the window.
api.window:subrole() -> string -- Returns the subrole of the window, whatever that means.
api.window:title() -> string -- Returns the title of the window (as UTF8).
api.window:topleft() -> point -- The top-left corner of the window in absolute coordinates.
api.window:unminimize() -- Un-minimizes the window.
api.window:windows_to_east() -- Get all windows east of this one, ordered by closeness.
api.window:windows_to_north() -- Get all windows north of this one, ordered by closeness.
api.window:windows_to_south() -- Get all windows south of this one, ordered by closeness.
api.window:windows_to_west() -- Get all windows west of this one, ordered by closeness.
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