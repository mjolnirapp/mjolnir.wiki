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
api.check_accessibility(shouldprompt) -> isenabled -- Returns whether accessibility is enabled. If passed `true`, promtps the user to enable it.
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
api.textgrid:protect() -- Prevents the textgrid from closing when your config is reloaded.
api.textgrid:resize(size) -- Resizes the textgrid to the number of rows and columns given in the size-table with keys {x,y}.
api.textgrid:resized = function() -- Calls the given function when the textgrid is resized. Defaults to nil.
api.textgrid:set(char, x, y, fg, bg) -- Sets the given character in the given position, where char is a UTF8 character thingy, x and y are grid spaces, fg and bg are CSS-like strings.
api.textgrid:settitle(title) -- Changes the title of the textgrid window.
api.textgrid:usefont(name, pointsize) -- Sets the new font of the textgrid, potentially changing its visible size (no resize event is fired).
api.textgrid:window() -> window -- Returns the api.window that represents this textgrid.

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

api.updates.available = function(isavailable) -- Called after api.updates.check() runs, with a boolean parameter specifying whether an update is available. Default implementation pushes a notification when an update is available with the tag 'showupdate'.
api.updates.check() -- Checks for an update. If one is available, calls api.updates.available(true); otherwise calls api.updates.available(false).

api.webview.clicked = function(str) -- When a link is clicked with a URL like 'hydra:foo', this function is called (if set) with 'foo' as its argument.
api.webview.closed = function() -- Called (if set) when the webview closes.
api.webview.open() -- Opens and returns a new webview instance; as with all other Hydra objects, it's just a table, and you're free to set whatever keys you want on it.
api.webview:loadfile(path) -- Loads the given file in the web view.
api.webview:loadstring(string, basepath) -- Loads the given string in the webview; basepath must be an absolute path.
api.webview:loadurl(url) -- Loads the given URL in the webview.
api.webview:setborderless(bool) -- Set whether a webview window has a border.
api.webview:sethasshadow(bool) -- Set whether a webview window has a shadow.
api.webview:setignoresmouse(bool) -- Set whether a webview window can be interacted with via the mouse.
api.webview:settitle(string) -- Set the title of a webview window.
api.webview:window() -> window -- Return the api.window that represents the given webview.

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
