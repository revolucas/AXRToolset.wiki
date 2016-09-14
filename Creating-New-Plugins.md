# Gettings Started
* Adding a new plugin is as simple as adding a new directory to _AXRToolset\scripts_.
* Use some of the more simple plugins as an example, such as LTXTidier.

# Tips
* Adding a .ignore file to a directory will be ignored by the _recurse_subdirectories_and_execute_ function. Useful if you want to require a *.lua into one of your plugin scripts and not have it auto-load into it's own global namespace.