Todo

ensure that _editors cannot be used before being set.

knockout editors for basic recall upon reload

Remote DevtoolsExtended triggered by chrome.storage.onChange

Change linearize to write into __qp[fileURL][line][col][turn][enters]
  * window.__qp_<fileURL> = []; 
  * var fnEnter = __qp[fileURL][line][col]; // line and col of function opening brace
  * var run = fnEnter[__qp.turn] = ( fnEnter[__qp.turn] || 0 ) + 1;

When the editor opens a js file, eval __qp[fileURL] -> [line][col][turn][enters] = strings

As the mouse goes over editor, extract line/col info

Present strings in table to the left of the source
  * sync with lines of source

Add Feedback button
  * Link github issues

More ways to save output
  * HTTP PUT to Orion
  * DAV support is in devtools-save, node module: https://github.com/mikedeboer/jsDAV

Bundle all three extensions into one for ease of install
  * devtoolsExtended can host others as built-ins.
  ** change default extn URLs and enable by default
  ** make extn id for devtools-save in QPP configurable
  * qpp
  * (modified) devtools-save

## Done

Switch to using canary on Mac
  * Inspector.json mismatch causes protocol errors and surprising failures.

Switch atopwi to websockets << not needed
  * wait to hear about websockets vs chrome.debugger
  * both use Inspector.json in trunk builds.