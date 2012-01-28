Provide the following informations:

* FireTray version
* Mozilla application + version
* Linux distro version
* GTK+ version
* Do you notice any errors in the javascript console (CTRL-Shift-J)

You can also build with debug on:
`cd src; DEBUG=ON make all`

I can also provide a debug version.

When debbuging, set `extensions.logging.enabled` to true, and launch your Mozilla application from an xterm. See if any ERRORs arise.
