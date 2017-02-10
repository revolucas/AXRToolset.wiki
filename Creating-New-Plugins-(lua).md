# Gettings Started
* Adding a new plugin is as simple as adding a new *.lua to _AXRToolset\scripts_.
* Application will automatically call OnApplicationBegin function for a script.
* Use some of the more simple plugins as an example, such as LTXTidier.
* see _core\ahk\lua_ahkfunctions.ahk_ for a list of exported AHK functionality.

# Tips
* Adding a .ignore file to a directory will be ignored by the _recurse_subdirectories_and_execute_ function. Useful if you want to require a *.lua into one of your plugin scripts and not have it auto-load into it's own global namespace.