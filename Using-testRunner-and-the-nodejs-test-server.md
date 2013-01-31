To use the simple test server:

1. Install [nodejs](http://nodejs.org)
2. Clone this project (and devtoolsExtended if you want to serve it as well).
3. cd qpp/http
4. node DAVServer.js

The server will echo the ports and directories served.

To use the testRunner devtools extension:

1. clone from https://github.com/johnjbarton/testRunner, 
1. install the testRunner as an unpacked Chrome extension on chrome://extensions developer mode 
1. run the node.js server as above,
1.  Use the [Remote Debugging](https://github.com/google/qpp/wiki/Remote-Debugging-with-the-Querypoint-Prototype) setup. 
1. Open devtools (eg shift+cntrl+I) on the devtoolsExtended window.
1. Select the testRunner panel.
1. Click `Load` to fill the panel with available tests. 
1. Filter the list with a RegExp in the input box, then Load again to see the filtered list.
1. Click `Run` to run with a watchdog timer, `Debug` to run without it.
