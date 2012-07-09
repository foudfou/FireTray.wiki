Please provide the following informations:

* FireTray version
* Mozilla application + version
* Linux distro version
* Desktop environment (if any)
* Window manager
* GTK+ version
* Do you notice any errors in the javascript console (CTRL-Shift-J)

**Additionally**, you can really help **_a lot_** by providing a VirtuakBox virtual machine with an environment identical to yours, that illustrates the problem you encounter.

If further info is needed, we might need a debug version, that can be built with:
`cd src; DEBUG=ON make all`. I can provide one on demand.
With the debug version, set `extensions.logging.enabled` to true in `about:config`, and launch your Mozilla application from an xterm (or check in the JS console). See if any ERRORs show up.
