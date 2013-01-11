The Querypoint Prototype uses Chrome Devtools technology so it supports remote debugging.  In fact, remote debugging is the only way to debug the Querypoint Prototype. (Currently you should use Chrome dev channel or Canary for the Querypoint Prototype)

Setup:
  1) Run two different copies of Chrome by using different values for [--user-data-directory](http://www.chromium.org/user-experience/user-data-directory).  For example, the directories might be chromeClient and chromeServer.
  2) Run one copy with --remote-debug-port=9222, eg
> chrome  --enable-experimental-extension-apis --user-data-dir=/work/chrome/chromeServerProfile --remote-debugging-port=9222

Open your target website in this browser.

  3) Run the other copy with a URL for the debug server, eg
> chrome  --enable-experimental-extension-apis --user-data-dir=/work/chrome/chromeClientProfile http://localhost:9222

  4) If you click on the images in the 9222 page, you will run normal chrome devtools remote debug. Instead, look for a puzzle icon in the title bar and click on it instead.

See also [Using the Test Server](Using the nodejs Test Server)