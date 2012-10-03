Switch to using canary on Mac
  * Inspector.json mismatch causes protocol errors and surprising failures.

Change linearize to write into __qp[fileURL][line][col][turn][enters]
  * window.__qp_<fileURL> = []; 
  * var fnEnter = __qp[fileURL][line][col]; // line and col of function opening brace
  * var run = fnEnter[__qp.turn] = ( fnEnter[__qp.turn] || 0 ) + 1;

When the editor opens a js file, eval __qp[fileURL] -> [line][col][turn][enters] = strings

As the mouse goes over editor, extract line/col info

Present strings

Switch atopwi to websockets
  * wait to hear about websockets vs chrome.debugger

