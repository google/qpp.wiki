## Status
* devtoolsExtended adequate, pretty solid.
* Editor adequate,
* transcoding working
* adequate trace data formatting and UI
* too buggy, some features not working

## Todo

Close issues

Bundle all three extensions into one for ease of install
  * devtoolsExtended can host others as built-ins.
  ** change default extn URLs and enable by default
  ** make extn id for devtools-save in QPP configurable
  * qpp
  * (modified) devtools-save

Add Feedback button
  * Link github issues

More ways to save output
  * HTTP PUT to Orion
  * DAV support is in devtools-save, node module: https://github.com/mikedeboer/jsDAV


On every function entry, 
  * if (__qp[fileURL_line_col]) { return __qp[file_line_col].apply(this,arguments); }
  * then if we edit file_URL at function line_col, 
  * break on that line,
  * compile the new source by eval on frame
  * set the ref to the new function
  * resume.

## Done
Create TraceViewModel for a AST branch

Present strings in table to the left of the source
  * sync with lines of source using indicator grabber over line numbers
  * alternate line coloring on source and data tables to visually connect them

Switch to flexbox model UI

preprocessingScript: 
  * Update Inspector.json, load dynamically for crx2app
  * ExtensionServer.js line 400 add param
  * wait for https://bugs.webkit.org/show_bug.cgi?id=80992 

Add [?] help button to status bar
Attach traceData to AST 
 * on demand when the file is selected in the editor


Document Dogfood setup

Change linearize to write into __qp[fileURL][offset][turn][callIndex]
  * At the top of each file: window.__qp_Trace[window._qp.turn] git <fileURL> = {}; // keys offsets, values {} 
  * var functionEntryCountByTurn = window.__qpF_fileURL[offset]; // position function opening brace
  * var functionEntryCount = functionEntryCountByTurn[__qp.turn] = ( functionEntryCountByTurn[__qp.turn] || 0 ) + 1;
  * window._qpThisTurnValues = window._qpV_<fileURL>[__qp.turn]; // top of file
  * var functionEntryValues = window._qpThisTurnValues


When the editor opens a js file, eval __qp[fileURL] -> [line][col][turn][enters] = strings

event intercepts.
 * fire load event after last script loaded. (not needed if preprocessingScript works).


Intercept addListeners to track turns. Begin with window, 'load'.
  * set global __qp.turn

ensure that _editors cannot be used before being set.

knockout editors for basic recall upon reload

Remote DevtoolsExtended triggered by chrome.storage.onChange


Switch to using canary on Mac
  * Inspector.json mismatch causes protocol errors and surprising failures.

Switch atopwi to websockets << not needed
  * wait to hear about websockets vs chrome.debugger
  * both use Inspector.json in trunk builds.