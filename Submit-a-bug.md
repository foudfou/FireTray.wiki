Please provide the following informations:

* FireTray version
* Mozilla application + version
* Linux distro version
* Desktop environment (if any)
* Window manager
* GTK+ version
* Do you notice any errors in the javascript console (CTRL-Shift-J)

**Additionally**, you can really help **_a lot_** by providing a VirtualBox virtual machine with an environment identical to yours, that illustrates the problem you encounter.

If further info is needed, we might need [a debug version](https://github.com/foudfou/FireTray/wiki/Build). I can provide one on demand.

With the debug version, enable logging by:
* setting `browser.dom.window.dump.enabled` to *true* in `about:config`
* `vi ~/.thunderbird/YOUR_PROFILE/extensions/\{9533f794-00b4-4354-aa15-c2bbda6989f8\}/modules/logging.jsm`, set `FIRETRAY_LOG_LEVEL = "All"`, and launch your Mozilla application from an xterm (or check in the JS console). See if any ERRORs show up.
